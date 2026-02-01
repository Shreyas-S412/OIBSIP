# SQL Injection Demonstration -- DVWA (Low Security)

## Objective

-   Demonstrate SQL Injection in a controlled DVWA lab
-   Educational testing only

## Tool

-   Damn Vulnerable Web Application (DVWA)

## Environment

-   Localhost
-   DVWA Security Level: Low

## Vulnerability

-   Unsanitized user input in SQL queries
-   Queries built using raw user-supplied data

## Payload Concept: UNION-Based SQL Injection

-   Purpose: Merges attacker-controlled output with legitimate query
    results
-   `'` : Closes the original SQL string context
-   `UNION` : Combines results of two SQL queries
-   `user()` : Returns the current database user
-   `database()` : Returns the active database name
-   `#` : Comments out the remaining SQL query

## Root Cause

-   Lack of input validation
-   No use of parameterized queries

## Impact

-   Authentication logic can be manipulated
-   Sensitive database metadata may be exposed

## Output

-   Login responses captured for analysis

## Mitigation / Prevention

-   Use prepared (parameterized) SQL statements
-   Implement strict server-side input validation
-   Apply least-privilege database access
