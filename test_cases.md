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

