# Trade Opportunities API

## Overview
FastAPI service that analyzes Indian market sectors and returns markdown trade reports.

## Setup
```bash
pip install fastapi uvicorn httpx
uvicorn app.main:app --reload
```

## Auth
Use header:
`x-api-key: secret123`

## Rate Limit
5 requests per minute per API key.

## Example
```bash
curl -H "x-api-key: secret123" http://127.0.0.1:8000/analyze/pharmaceuticals
```