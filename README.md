# async-Hyper-Jump-Upload
async Hyper Jump Upload
[README.md](https://github.com/user-attachments/files/21565448/README.md)
# File Upload API Documentation

This API allows users to upload archive files (.zip, .rar) with built-in automatic registration if the user is not yet registered.

---

## API Endpoint

**POST http://showbusiness.top/upload_archive**

### Authentication

- Requires `user_id` and `token` as form fields.
- Get your token from the Telegram bot: https://t.me/HyperJumpRobot

---

## File Requirements

| Parameter       | Value              |
|----------------|--------------------|
| Field name      | `file`              |
| Max size        | 20 MB               |
| Allowed types   | .zip, .rar          |

---

## Automatic Registration

If a user is not registered, the system will automatically register them upon file upload using the provided `user_id`.

---

## Rate Limit

- 1 request per second
- If exceeded, server will return HTTP 429 Too Many Requests

---

## Example Usage (Python aiohttp)

```python
import aiohttp
import asyncio
from loguru import logger

async def upload():
    url = "http://showbusiness.top/upload_archive"

    file_path = "file.zip"
    user_id = "123456789"  # Replace with your real user_id
    token = "your-token"   # Replace with your real token from @HyperJumpRobot

    form = aiohttp.FormData()
    form.add_field("user_id", user_id)
    form.add_field("token", token)

    with open(file_path, "rb") as f:
        form.add_field("file", f, filename="file.zip", content_type="application/zip")

        async with aiohttp.ClientSession() as session:
            async with session.post(url, data=form) as resp:
                logger.info(f"Status: {resp.status}")
                logger.info(f"Response: {await resp.json()}")
                return resp.status

asyncio.run(upload())
```

---

## Response

Returns a JSON object with:

- `status`: HTTP status code (e.g., 200 OK, 401 Unauthorized, 429 Too Many Requests)
- `message`: Upload result or error explanation

---

## Notes

- Make sure your file size and type match the allowed formats.
- You must include both `user_id` and `token` in the request.
- Do not send requests more frequently than once per second.
