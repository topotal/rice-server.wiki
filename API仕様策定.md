## GET /api/v1/users

### response

- []
  - id
  - name
  - created_at
  - updated_at


## GET /api/v1/users/:id

### response

- id
- name
- created_at
- updated_at


## GET /api/v1/user_profiles/:id

### response

- id
- screen_name
- description
- icon_path
- created_at
- updated_at


## PATCH /api/v1/user_profiles/:id

### request

- screen_name
- description
- icon_content

### response

- id
- screen_name
- description
- icon_path
- created_at
- updated_at


## GET /api/v1/brands

### response

- []
  - id
  - name
  - thumbnail_path
  - image_path
  - created_at
  - updated_at


## GET /api/v1/brands/:id

### response

- id
- name
- thumbnail_path
- image_path
- created_at
- updated_at


## POST /api/v1/brands

### request

- name
- image_content
- created_at
- updated_at


## GET /api/v1/cooks

### request

- user_id

### response

- []
  - id
  - image
  - rate
  - comment
  - brand_id
  - timeline[]
    - seconds
    - step_type
  - published
  - created_at
  - updated_at


## GET /api/v1/cooks/:id

### response

- id
- image
- rate
- comment
- brand_id
- timeline[]
  - seconds
  - step_type
- published
- created_at
- updated_at


## POST /api/v1/cooks

### request

- image
- rate
- comment
- brand_id
- timeline[]
  - seconds
  - step_type
- published

### response

- id
- image
- rate
- comment
- brand_id
- timeline[]
  - seconds
  - step_type
- published
- created_at
- updated_at

