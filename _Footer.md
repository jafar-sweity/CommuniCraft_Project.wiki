{ "info": { "\_postman_id": "9d207a39-cd08-4031-8222-86c66873480d",
"name": "Authentication", "schema":
"https://schema.getpostman.com/json/collection/v2.0.0/collection.json",
"\_exporter_id": "24747664" }, "item": \[ { "name": "Sign Up",
"request": { "method": "GET", "header": \[\], "description": "\# Auth
Signup`\n`{=tex}`\nThis `{=tex}endpoint allows users to sign up for a
new account.`\n`{=tex}`\n`{=tex}\## Request`\n`{=tex}`\n`{=tex}\###
Request URL`\n`{=tex}`\n`{=tex}- Method: POST`\n`{=tex}- URL:
`localhost:3000/auth/signup``\n    `{=tex}`\n`{=tex}`\n`{=tex}\###
Request Body`\n`{=tex}`\n`{=tex}- Type: Raw`\n`{=tex}-
Payload:`\n    `{=tex}`\n    `{=tex}`json\n        {\n          \"name\": \"\",\n          \"role\": \"\",\n          \"status\": \"\",\n          \"email\": \"\",\n          \"mobile_number\": \"\",\n          \"password\": \"\",\n          \"profile_picture_url\": \"\",\n          \"bio\": \"\",\n          \"salary\": 0\n        }\n    \n``\n    `{=tex}`\n`{=tex}`\n`{=tex}\##
Response`\n`{=tex}`\n`{=tex}- Status: 201`\n`{=tex}- Content-Type:
application/json`\n    `{=tex}`\n`{=tex}`\n`{=tex}\### Response
Body`\n`{=tex}`\n`{=tex}`json\n{\n  \"message\": \"\",\n  \"success\": true,\n  \"token\": \"\"\n}\n\n``\n`{=tex}`\n`{=tex}\##
Example
Response`\n`{=tex}`\n`{=tex}`json\n{\n  \"message\": \"\",\n  \"success\": true,\n  \"token\": \"\"\n}\n\n`"
}, "response": \[ { "name": "Create User", "originalRequest": {
"method": "POST", "header": \[\], "body": { "mode": "raw", "raw":
"{`\r\n  `{=tex}\"name\":\"Farah Elhasan\",`\r\n  `{=tex}\"role\":
\"projectManager\",`\r\n  `{=tex}\"status\":
\"active\",`\r\n  `{=tex}\"email\":
\"farahelhasasn32@gmail.com\",`\r\n  `{=tex}\"mobile_number\":
\"059643574\"
,`\r\n  `{=tex}\"password\":\"farahelhasan\",`\r\n  `{=tex}\"profile_picture_url\":
\"image.png\",`\r\n  `{=tex}\"bio\":\"I am farah farah elhasan\"
,`\r\n  `{=tex}\"salary\": 1600`\r\n`{=tex}}", "options": { "raw": {
"language": "json" } } }, "url": "localhost:3000/auth/signup" },
"status": "Created", "code": 201, "\_postman_previewlanguage": "json",
"header": \[ { "key": "X-Powered-By", "value": "Express" }, { "key":
"Set-Cookie", "value":
"token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImZhcmFoZWxoYXNhc24zMkBnbWFpbC5jb20iLCJpYXQiOjE3MTEzNzc5NzEsImV4cCI6MTcxMTk4Mjc3MX0.G3dwAGuXmr6jr-XnWdnNLZDzSZFz-S6fKplYWIudrW4;
Max-Age=604800; Path=/; Expires=Mon, 01 Apr 2024 14:46:11 GMT; HttpOnly"
}, { "key": "Content-Type", "value": "application/json; charset=utf-8"
}, { "key": "Content-Length", "value": "255" }, { "key": "ETag",
"value": "W/\"ff-MVYynGXIQokE7ZBLJ5CVI7Pri5M\"" }, { "key": "Date",
"value": "Mon, 25 Mar 2024 14:46:11 GMT" }, { "key": "Connection",
"value": "keep-alive" }, { "key": "Keep-Alive", "value": "timeout=5" }
\], "cookie": \[\], "body": "{`\n    `{=tex}\"message\": \"User Farah
Elhasan created successfully\",`\n    `{=tex}\"success\":
true,`\n    `{=tex}\"token\":
\"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImZhcmFoZWxoYXNhc24zMkBnbWFpbC5jb20iLCJpYXQiOjE3MTEzNzc5NzEsImV4cCI6MTcxMTk4Mjc3MX0.G3dwAGuXmr6jr-XnWdnNLZDzSZFz-S6fKplYWIudrW4\"`\n`{=tex}}"
} \] } \] }
