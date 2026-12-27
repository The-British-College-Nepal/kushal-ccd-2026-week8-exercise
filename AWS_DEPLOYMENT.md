# Week 8 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `calculator-api-1.0.0.jar` to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Kushal Timalsena
- **Student ID:** 7576188
- **AWS Region:** ap-southeast-2
- **Elastic Beanstalk URL:** http://rest-calc-api-7576188-env.eba-ark9wx4p.ap-southeast-2.elasticbeanstalk.com
- **POST `/api/calculate` Tested:** Yes (`POST /api/calculate [201] -> {"operation":"power","a":3.0,"b":4.0,"result":81.0,"timestamp":"2026-12-27T07:25:40.140992135Z"}`)
- **Cleanup Confirmed (EB Environment Terminated):** Yes (terminated `rest-calc-api-7576188-env` / `e-ah2p642wjx` and deleted application `rest-calc-api-7576188`)

## Reflection & Observations
1. **`GET /api/{operation}` vs. `POST /api/calculate`:** `GET /api/{operation}` is a safe, idempotent query endpoint that computes and returns a result without mutating server-side history (repeated identical requests leave server state unchanged). `POST /api/calculate` is a state-changing operation that computes the result, creates a timestamped `CalculationResponse` entry in server memory (`history`), and returns HTTP `201 Created`; `DELETE /api/history` resets that stored collection.
2. **Live `RestApiClient` Output Against AWS Elastic Beanstalk:**
   ```text
   POST /api/calculate [201] -> {"operation":"power","a":3.0,"b":4.0,"result":81.0,"timestamp":"2026-12-27T07:25:40.140992135Z"}
   GET  /api/history   [200] -> [{"operation":"power","a":3.0,"b":4.0,"result":81.0,"timestamp":"2026-12-27T07:25:40.140992135Z"}]
   ```
   Also verified `GET /` (`{"status":"ok","service":"ccd-week8-calculator-api"}`), `GET /api/power?a=2&b=8` (`256.0`), and `DELETE /api/history` (`{"cleared":true}`).
3. **HTTP Status Code Semantics (`200`, `201`, `400`):** `200 OK` signals a successful read/query or deletion response; `201 Created` tells REST clients a new resource/record was created in calculation history via `POST`; `400 Bad Request` distinguishes client-side validation errors (such as divide-by-zero or unknown operation) from server crashes (`500`), enabling clients to display actionable error messages without retrying bad input.
4. **Packaging & Deployment Notes:** Compiled and packaged `calculator-api-1.0.0.jar` (19 MB Spring Boot fat JAR) with Maven + Java 21 (`5/5` JUnit tests passing) and deployed to `64bit Amazon Linux 2023 v4.14.9 running Corretto 21` (`SingleInstance`, `t3.micro`) in `ap-southeast-2`, reaching `Green (Ok)` health cleanly.
5. **Cleanup Verification:** Ran `aws elasticbeanstalk terminate-environment` on `rest-calc-api-7576188-env`, waited for `environment-terminated`, and deleted application `rest-calc-api-7576188` via `aws elasticbeanstalk delete-application`.
