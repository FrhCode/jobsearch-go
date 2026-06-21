# APAC Job Scraper Go

Standalone Go + HTMX + Tailwind CDN job scraper for APAC-friendly remote developer jobs.

## Sources now

- RemoteOK
- Remotive
- Arbeitnow
- Working Nomads (currently returns 0 with static parser; needs improvement)
- Company Careers (built-in APAC company seed list)
- Greenhouse ATS company boards
- Lever ATS company boards
- Ashby ATS company boards
- Workable ATS company boards
- Himalayas
- Wellfound
- JobStreet Singapore
- SEEK Australia


## Setup

```bash
cd /home/farhan/apac-job-scraper-go
cp .env.example .env
# edit DATABASE_URL if needed
```

Default DB:

```env
DATABASE_URL=postgres://postgres:***@10.8.0.4:5432/apac_jobs?sslmode=disable
APP_ADDR=:8080
```

## Run migrations

```bash
go run ./cmd/migrate
```

`cmd/migrate` tries to create database `apac_jobs` if missing.

## Scrape

```bash
go run ./cmd/scraper remoteok
go run ./cmd/scraper remotive
go run ./cmd/scraper arbeitnow
go run ./cmd/scraper workingnomads
go run ./cmd/scraper companycareers
go run ./cmd/scraper greenhouse
go run ./cmd/scraper lever
go run ./cmd/scraper ashby
go run ./cmd/scraper workable
go run ./cmd/scraper himalayas
go run ./cmd/scraper wellfound
go run ./cmd/scraper jobstreet
go run ./cmd/scraper seek

go run ./cmd/scraper all
```

## Web UI

```bash
go run ./cmd/server
```

Open:

```text
http://10.8.0.4:8080
```

If local only:

```text
http://127.0.0.1:8080
```

## Verify

```bash
gofmt -w .
go test ./...
go vet ./...
go build ./cmd/migrate
go build ./cmd/scraper
go build ./cmd/server
rm -f migrate scraper server
```
# jobsearch-go
