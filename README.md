# cloudbinary-fde-portal
to create ci/cd 
1. backend/requirements.txt
Why it exists: Defines only the runtime packages bundled into the AWS Lambda deployment zip (fastapi, mangum, pydantic, numpy, pypdf).
Key FDE lesson: Notice boto3 is not here because AWS Lambda’s Python 3.12 runtime already includes boto3. Keeping the Lambda zip lean reduces cold-start time and packaging size (mangum bridges API Gateway events to FastAPI; numpy powers fast cosine similarity without a heavy vector DB client).

2. backend/requirements-dev.txt
Why it exists: Adds laptop-only tooling on top of -r requirements.txt: boto3, uvicorn (local ASGI server), pytest + httpx (API tests), and moto[server,dynamodb,s3,sns,sqs,ses,stepfunctions] (local AWS emulator).
Key FDE lesson: Separating requirements.txt from requirements-dev.txt prevents test frameworks and moto from inflating production Lambda artifacts.