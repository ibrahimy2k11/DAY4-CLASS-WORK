FROM postgres:15-alpine
# copy initialization script
COPY init-database.sql /docker-entrypoint-initdb.d/
# set environmental variables
ENV POSTGRES_DB=nimc_db
ENV POSTGRES_USER=nimc_user
ENV POSTGRES_PASSWORD=nimc_password
EXPOSE 5432
