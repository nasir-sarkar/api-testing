# Test Cases: Restful Booker API

**Base URL:** `https://restful-booker.herokuapp.com`
**Tester:** Nasir Sarkar
**Scope:** `POST /booking` and `GET /booking/{id}` (3 scenarios only)

> All three cases were run in Postman and the actual results are recorded below.

---

## TC-01: Create booking with all fields correct

| Item | Details |
|---|---|
| **Endpoint** | `POST /booking` |
| **Priority** | High |
| **Precondition** | None. `POST /booking` does not need a token. |
| **Headers** | `Content-Type: application/json`, `Accept: application/json` |

**Request body**

```json
{
    "firstname": "Nasir",
    "lastname": "Sarkar",
    "totalprice": 5000,
    "depositpaid": true,
    "bookingdates": {
        "checkin": "2026-11-01",
        "checkout": "2026-11-05"
    },
    "additionalneeds": "Breakfast"
}
```

**Steps**

1. Open the `POST /booking` request in Postman.
2. Paste the body above and set the headers.
3. Click Send.

**Expected result**

- Status code: `200 OK`
- Response body contains `bookingid` (integer)
- Response body contains a `booking` object whose values match the request body exactly (`firstname` = `Nasir`, `lastname` = `Sarkar`, `totalprice` = `5000`, `depositpaid` = `true`, `checkin` = `2026-11-01`, `checkout` = `2026-11-05`, `additionalneeds` = `Breakfast`)

**Actual result:** Status `200 OK`. Response contained `bookingid` (4791) and a `booking` object with all values matching the request body.

**Status:** Pass

---

## TC-02: Create booking with `firstname` missing

| Item | Details |
|---|---|
| **Endpoint** | `POST /booking` |
| **Priority** | High |
| **Precondition** | None |
| **Headers** | `Content-Type: application/json`, `Accept: application/json` |

**Request body** (the `firstname` field is removed)

```json
{
    "lastname": "Sarkar",
    "totalprice": 5000,
    "depositpaid": true,
    "bookingdates": {
        "checkin": "2026-11-01",
        "checkout": "2026-11-05"
    },
    "additionalneeds": "Breakfast"
}
```

**Steps**

1. Open the `POST /booking` request in Postman.
2. Remove the `firstname` line from the body.
3. Click Send and note the status code and response body.

**Expected result**

- The booking must **not** be created successfully.
- Status code: `500 Internal Server Error`. This API does not return a `400` for missing fields; it normally fails with a server error instead.
- Response body is plain text (`Internal Server Error`), not a JSON booking object, and contains no `bookingid`.

**Note:** The API returns `500` (not `400`) for a missing required field. This was confirmed by running the request.

**Actual result:** Status `500 Internal Server Error`. Response body was plain text `Internal Server Error`; no `bookingid` and no booking was created.

**Status:** Pass

---

## TC-03: Get booking using an id that does not exist

| Item | Details |
|---|---|
| **Endpoint** | `GET /booking/{id}` |
| **Priority** | High |
| **Precondition** | The chosen id must not exist. |
| **Headers** | `Accept: application/json` |

**Test data:** `id = 99999999` (a very large number that is unlikely to exist)

**Request:** `GET https://restful-booker.herokuapp.com/booking/99999999`

**Steps**

1. Open the `GET /booking/{id}` request in Postman.
2. Replace the id in the URL with `99999999`.
3. Click Send.

**Expected result**

- Status code: `404 Not Found`
- Response body is plain text (`Not Found`), not a JSON booking object.

**Actual result:** Status `404 Not Found`. Response body was plain text `Not Found`.

**Status:** Pass

---

## Summary

| ID | Scenario | Endpoint | Expected Status | Actual Status | Pass / Fail |
|---|---|---|---|---|---|
| TC-01 | All fields correct | `POST /booking` | 200 | 200 | Pass |
| TC-02 | `firstname` missing | `POST /booking` | 500 | 500 | Pass |
| TC-03 | Non-existent id | `GET /booking/{id}` | 404 | 404 | Pass |
