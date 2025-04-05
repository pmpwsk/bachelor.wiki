# NextCloud
- `sudo docker stop nc && sudo docker rm nc` (only if Nextcloud was previously used, also drop and re-create the database)
- `sudo docker run -d --name nc --network host nextcloud`
- Open http://10.0.0.10:80

## PostgreSQL connection
- Username: nc
- Password: 123
- Database: nc
- Hostname: localhost:5433

## CockroachDB connection
- Username: nc
- Password: 123
- Database: nc
- Hostname: 10.0.0.10:2000

See the "CockroachDB compatibility" section below!

## Citus connection
- Username: nc
- Password: 123
- Database: nc
- Hostname: localhost:5434

See the "Citus compatibility" section below!

## YDB connection
- Username: root
- Password: 123
- Database: local
- Hostname: localhost:5431

## CockroachDB compatibility
- `SET CLUSTER SETTING sql.defaults.serial_normalization = "virtual_sequence";`

## Citus compatibility
- Install Nextcloud on bare PostgreSQL
- Connect to the database to issue commands
- `\o /home/bt/table-info.txt` (adjust the path if necessary)
- ```
    WITH primary_keys AS (
        SELECT
            tc.table_schema, 
            tc.table_name, 
            kcu.column_name
        FROM 
            information_schema.table_constraints AS tc 
        JOIN information_schema.key_column_usage AS kcu
            ON tc.constraint_name = kcu.constraint_name
            AND tc.table_schema = kcu.table_schema
        WHERE 
            tc.constraint_type = 'PRIMARY KEY'
    ),
    foreign_keys AS (
        SELECT
            tc.table_schema, 
            tc.table_name, 
            kcu.column_name, 
            ccu.table_schema AS foreign_table_schema,
            ccu.table_name AS foreign_table_name,
            ccu.column_name AS foreign_column_name
        FROM 
            information_schema.table_constraints AS tc 
        JOIN information_schema.key_column_usage AS kcu
            ON tc.constraint_name = kcu.constraint_name
            AND tc.table_schema = kcu.table_schema
        JOIN information_schema.constraint_column_usage AS ccu
            ON ccu.constraint_name = tc.constraint_name
        WHERE 
            tc.constraint_type = 'FOREIGN KEY'
    )
    SELECT
        c.table_schema,
        c.table_name,
        c.column_name,
        c.data_type,
        c.is_nullable,
        c.column_default,
        pk.column_name AS primary_key,
        fk.column_name AS foreign_key,
        fk.foreign_table_schema,
        fk.foreign_table_name,
        fk.foreign_column_name
    FROM 
        information_schema.columns c
    LEFT JOIN primary_keys pk
        ON c.table_schema = pk.table_schema
        AND c.table_name = pk.table_name
        AND c.column_name = pk.column_name
    LEFT JOIN foreign_keys fk
        ON c.table_schema = fk.table_schema
        AND c.table_name = fk.table_name
        AND c.column_name = fk.column_name
    WHERE 
        c.table_schema NOT IN ('information_schema', 'pg_catalog')
        AND c.table_name LIKE 'oc_%'  -- Filter for tables that start with 'oc_'
    ORDER BY 
        c.table_schema, c.table_name, c.ordinal_position;
    ```
- Copy the file `/home/bt/table-info.txt` to `input.txt` in my CitusScript's folder
- Run my CitusScript by installing .NET 9 and executing `dotnet run` in the script's folder
- ```
    DO
    $$
    DECLARE
        r RECORD;
    BEGIN
        -- Remove UNIQUE, EXCLUDE, and FOREIGN KEY constraints
        FOR r IN
            SELECT conname, conrelid::regclass AS table_name
            FROM pg_constraint
            WHERE contype IN ('u', 'x', 'f') -- 'u' for UNIQUE, 'x' for EXCLUDE, 'f' for FOREIGN KEY
            AND conrelid::regclass::text LIKE 'oc_%'
        LOOP
            EXECUTE format('ALTER TABLE %I DROP CONSTRAINT %I;', r.table_name, r.conname);
        END LOOP;
    END
    $$;
    ```
- ```
    DO
    $$
    DECLARE
        r RECORD;
    BEGIN
        -- Remove UNIQUE, EXCLUDE, and FOREIGN KEY constraints
        FOR r IN
            SELECT conname, conrelid::regclass AS table_name
            FROM pg_constraint
            WHERE conrelid::regclass::text LIKE 'oc_%'
        LOOP
            EXECUTE format('ALTER TABLE %I DROP CONSTRAINT %I CASCADE;', r.table_name, r.conname);
        END LOOP;
    END
    $$;
    ```
- ```
    DO
    $$
    DECLARE
        r RECORD;
    BEGIN
        -- Loop through all unique indexes on tables starting with 'oc_'
        FOR r IN
            SELECT indexname, tablename, indexdef
            FROM pg_indexes
            WHERE tablename LIKE 'oc_%'
            AND indexdef LIKE '%UNIQUE%'
        LOOP
            -- Drop the unique index
            EXECUTE format('DROP INDEX IF EXISTS %I;', r.indexname);

            -- Recreate the index as non-unique by removing 'UNIQUE' from the definition
            -- The indexdef contains the index creation statement, so we replace 'UNIQUE' with ''
            EXECUTE replace(r.indexdef, 'UNIQUE', '');
        END LOOP;
    END
    $$;
    ```
- Excecute the commands that the CitusScript printed in the console