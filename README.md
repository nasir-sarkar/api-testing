# Restful Booker API Testing

API testing of [Restful Booker](https://restful-booker.herokuapp.com) using Postman and Newman.

## Features

- Postman collection with test scripts
- Environment variables for base URL, token and booking ID
- Request chaining: the created booking ID is used to fetch the booking
- Newman HTML report
- Written test cases

## Postman Collection

| Request | Method | What is checked |
|---|---|---|
| `/auth` | POST | Status is 200 and a token is returned |
| `/booking` | POST | Status is 200, a booking ID is returned and the first name is correct |
| `/booking/{id}` | GET | Status is 200 and the first name is correct |

Last recorded Newman run: 3 requests, 6 assertions, 0 failures.

## Manual Test Cases

`test_cases.md` contains 3 test cases, all passed in Postman:

| ID | Scenario | Expected status |
|---|---|---|
| TC-01 | Create a booking with all fields | 200 |
| TC-02 | Create a booking without `firstname` | 500 |
| TC-03 | Get a booking that does not exist | 404 |

## Files

```text
├── sqa.postman_collection.json    # Requests and test scripts
├── sqa.postman_environment.json   # Environment variables
├── test_cases.md                  # Test cases
├── report.html                    # Newman report
└── Screenshot_Newman_Report.png   # Report screenshot
```

## Setup

You need Node.js.

```bash
git clone https://github.com/nasir-sarkar/api-testing.git
cd api-testing
npm install -g newman newman-reporter-html
```

## Run Tests

```bash
newman run sqa.postman_collection.json -e sqa.postman_environment.json -r cli,html --reporter-html-export report.html
```

## Author

**Nasir Sarkar** — [Portfolio](https://nasir-sarkar.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/nasir-sarkar)
