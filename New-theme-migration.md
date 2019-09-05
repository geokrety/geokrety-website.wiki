This page list new-theme requirements or important informations

# to update

- [php version 7.3 image](https://github.com/geokrety/geokrety-website-docker-base/tree/php73) : latest docker image is required
- db env. : default db user `geokrety`, db name `geokrety`

## update database schema 
- database type is `utf8mb4_unicode_ci`
- database export: cf. [00_database-create-geokrety-db.sql](https://github.com/geokrety/geokrety-website/blob/feature/new-theme/docker/mariadb/00_database-create-geokrety-db.sql)
- database update: cf. [DB_UPGRADE.md](https://github.com/geokrety/geokrety-website/blob/feature/new-theme/DB_UPGRADE.md)


# additional hints

## log level
- to set fatfree framework (f3) debug level : [GK_DEBUG=3](https://fatfreeframework.com/3.6/framework-variables)

