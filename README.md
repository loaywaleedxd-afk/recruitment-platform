# Recruitment Platform

A backend for managing job candidates: profiles, skills, tags, hiring stages and CV files. It is split into three Spring Boot services behind one API gateway.

Built with one other engineer during my internship at Banque Misr (July–August 2026).

**Java 21 · Spring Boot 4.1 · Spring Cloud Gateway · Spring Security (JWT) · Spring Data JPA · PostgreSQL**

## Services

| Service | Port | Responsibility |
|---|---|---|
| `api_gateway` | 8080 | Single entry point. Checks the JWT and passes the user's id and roles on |
| `user_auth` | 8081 | Registration, login, refresh tokens, logout and role changes |
| `candidate` | 8082 | Candidates, skills, tags, hiring status and CV files |

`user_auth` and `candidate` each have their own database.

## Highlights

- **Refresh token rotation:** each refresh token works once, and changing a user's roles revokes their existing refresh tokens.
- **Admin safeguards:** the last remaining admin can't be removed, and an admin can't change another admin's roles.
- **Candidate search:** filter by text, status, tag or skill, with paging.
- **CV uploads:** PDF and Word only, 5 MB each, up to 5 per candidate, stored under generated file names.

## API

All requests go through the gateway. Send `Authorization: Bearer <accessToken>` on everything except register and login.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Log in and get tokens |
| POST | `/api/auth/refresh` | Exchange a refresh token for new tokens |
| POST | `/api/auth/logout` | Revoke a refresh token |
| PATCH | `/api/auth/users/{id}/roles` | Change a user's roles |
| POST, GET | `/api/candidates` | Create or search candidates |
| GET, PUT, DELETE | `/api/candidates/{id}` | Read, update or delete a candidate |
| PATCH | `/api/candidates/{id}/status` | Move a candidate to another hiring stage |
| GET | `/api/candidates/skills` | List all skills |
| POST, GET | `/api/candidates/{id}/cvs` | Upload or list CVs |
| GET | `/api/candidates/{id}/cvs/{cvId}/download` | Download a CV |
| DELETE | `/api/candidates/{id}/cvs/{cvId}` | Delete a CV |

Hiring stages: `NEW`, `SCREENING`, `INTERVIEW`, `OFFER`, `HIRED`, `REJECTED`.

## Configuration

| Variable | Used by | Purpose |
|---|---|---|
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | `user_auth`, `candidate` | PostgreSQL connection |
| `APP_JWT_SECRET` | `api_gateway`, `user_auth` | Signing key, 32 or more characters, the same in both |
| `USER_AUTH_URL`, `CANDIDATE_URL` | `api_gateway` | Service addresses (default: localhost) |

## Running locally

You need JDK 21, Maven and two PostgreSQL databases. Set the variables above, then start each service in its own terminal:

```bash
mvn -f services/user_auth/pom.xml spring-boot:run
mvn -f services/candidate/pom.xml spring-boot:run
mvn -f services/api_gateway/pom.xml spring-boot:run
```
