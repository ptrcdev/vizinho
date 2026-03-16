# ADR 001 — Database: PostgreSQL + PostGIS

**Status:** Accepted  
**Date:** March 2026  
**Author:** Patrícia Almeida

---

## Context

Vizinho's core features are fundamentally geospatial. Every feed query, notification dispatch, and neighbourhood verification involves distance calculations and polygon containment checks. The database choice determines how cleanly and performantly these operations can be expressed.

The main candidates considered were:

1. **PostgreSQL + PostGIS**
2. **MongoDB** (with 2dsphere indexes)
3. **PostgreSQL with manual lat/lng columns** (no PostGIS)

---

## Decision

**PostgreSQL 16 with the PostGIS extension.**

---

## Reasons

### Against MongoDB
MongoDB's 2dsphere index supports basic geo queries (`$near`, `$geoWithin`) and would work for simple radius filtering. However:

- It lacks the expressiveness of PostGIS for complex polygon operations (neighbourhood boundary checks, fuzzy coordinate rounding to grid)
- Joining geospatial data with relational data (users ↔ neighbourhoods ↔ posts) is awkward in a document model
- The team has stronger PostgreSQL expertise and TypeORM supports PostGIS geometry types natively

### Against plain lat/lng columns
Storing latitude and longitude as float columns and calculating distances in application code (Haversine formula) is a common antipattern:

- No spatial indexing — every radius query becomes a full table scan
- Distance calculations at the application layer means fetching more rows than needed before filtering
- Cannot express polygon containment (neighbourhood boundary verification) without pulling all polygon vertices into memory

### For PostGIS
- `ST_DWithin` with a `GEOGRAPHY` cast calculates true spherical distances in metres — accurate at city scale without any application-layer math
- `GIST` spatial indexes make radius queries fast even as the posts table grows
- `ST_Contains` / `ST_Within` for neighbourhood boundary verification is a single SQL predicate
- TypeORM supports PostGIS `geometry` columns via the `typeorm` + `pg` driver directly
- The PostGIS query patterns are highly legible and well-documented — maintainable by future contributors

---

## Consequences

- **Positive:** Geo queries are simple, fast, and accurate. Neighbourhood verification is a single DB call.
- **Positive:** Spatial indexes handle scale without application-layer workarounds.
- **Negative:** PostGIS requires the extension to be enabled on the RDS instance (`CREATE EXTENSION postgis`) — one extra setup step in Terraform.
- **Negative:** Local development Docker image must use `postgis/postgis` instead of the standard `postgres` image.
- **Accepted:** Both consequences are minor and one-time costs.
