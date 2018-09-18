First access the postgres server

    ssh dpadmin@gateway
    ssh postgres

then make a dump. **heh heh rob wrote dump** This USED to work, or so rob thinks even though it throws an error now

    pg_dump --host localhost --username "iida_dashboard" --no-password  --format plain  --no-owner --create --clean --inserts --column-inserts --no-privileges --verbose --file "iida_dashboard_prod.20180817.sql" "iida_dashboard_prod"


if you are using the program [TablePlus](https://tableplus.io/) just paste in the following as options

    --format plain  --no-owner --create --clean --inserts --column-inserts --no-privileges 