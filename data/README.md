MovieLens `ml-latest-small` is downloaded and loaded into the DB **automatically** (`loader` service, see the README).
You can leave this folder empty.

Only if you want to use CSVs you downloaded yourself (e.g. offline), put them here as shown below. They are used instead of the download.

```
data/ml-latest-small/movies.csv
data/ml-latest-small/links.csv
data/ml-latest-small/ratings.csv
```

https://grouplens.org/datasets/movielens/latest/ (ml-latest-small.zip)

- Inside the containers the folder appears as `/data/` (`app`, `loader` and `db`, read-only).
- To read a CSV directly from the DB, use `LOAD DATA LOCAL INFILE`:
  `docker compose -f env/docker-compose.yml exec db mysql --local-infile=1 -urecco -preccopass recco`
  → `LOAD DATA LOCAL INFILE '/data/ml-latest-small/movies.csv' INTO TABLE ...`
- CSVs in this folder are not committed to git (.gitignore). The MovieLens license prohibits commercial use.
