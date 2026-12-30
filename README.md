
# Loaner Request – ServiceNow Scoped Application

A custom ServiceNow scoped application built and tested in a Personal Developer Instance (PDI) as part of my hands-on ServiceNow development journey.

## Project Overview

The Loaner Request application manages loaner item requests and demonstrates ServiceNow application development concepts, client-side scripting, and application security.

## Application Details

| Property | Details |
|---|---|
| Application | Loaner Request |
| Application Scope | `x_2093499_loaner_0` |
| Main Table | `x_2093499_loaner_0_loaner_request` |
| Platform | ServiceNow PDI |

## Features & Implementations

### 1. Configuration Item-Based Item Type

- Implemented a Client Script to identify the selected Configuration Item (CI).
- Used the `configuration_item` reference field.
- Used `g_form.getReference()` to retrieve CI details.
- Automatically populated the `item_type` field based on the selected CI.
- Adjusted field read-only behaviour based on the selected CI.

### 2. Application Security & Cross-Scope Access

- Configured Application Access settings.
- Tested cross-scope access from Global scope.
- Used GlideRecord to query Loaner Request records.
- Verified how `Can Read` and `Can Update` permissions affect record operations.
- Tested Restricted Caller Access records.

### 3. Application Development Concepts

- Scoped application development
- Tables and dictionary fields
- Reference fields
- Client Scripts
- GlideForm (`g_form`)
- GlideRecord
- Application Access
- Cross-Scope Security

## Technical Skills Demonstrated

`ServiceNow` `JavaScript` `GlideForm` `GlideRecord` `Client Scripts` `Application Security` `ACLs` `Scoped Applications`

## Development Environment

- ServiceNow Personal Developer Instance (PDI)
- ServiceNow Studio
- GitHub for source control

## Project Status

**Completed implementations:** Client Script configuration and Application Access security testing.

This is a learning and demonstration project developed in a personal ServiceNow instance. It is not intended as a production-ready application.
