## GET /api/v1/users/

### response

- []
  - id
  - name
  - created_at
  - updated_at

## GET /api/v1/users/:id

- id
- name
- created_at
- updated_at

## GET /api/v1/cooks/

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


## POST /api/v1/cooks/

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

