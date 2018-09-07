##  Users
| __Column name__ | __DataTyoe__ | __Description__ |
|-------------|------------|------------|
| id         | int     | null: false; uniqueness: true; presence: true      |
| email         | string | null: false; uniqueness: true; presence: true     |
| session_token         | string     | null: false      |
| password_digest         | string | null: false     |
| age  | int | null: false; presence: true |
| gender | string | null: false; presence: true |
| about | text |  |
| firstname | string | null: false; presence: true |
| lastname | string | null: false; presence: true |
| image_url | string | null: false |
| created_at | string | null: false |
| updated_at | string | null: false |
* index on username

##  Reviews
| __Column name__ | __DataTyoe__ | __Description__ |
|-------------|------------|------------|
| id         | int     | null: false; uniqueness: true; presence: true      |
| title         | string | null: false     |
| author_id         | int     | null: false      |
| house_id         | int | null: false     |
| body | string | null: false; presence: true |
| created_at | string | null: false |
| updated_at | string | null: false |

* index on guest_id and house_id

##  Houses
| __Column name__ | __DataTyoe__ | __Description__ |
|-------------|------------|------------|
| id         | int     | null: false; uniqueness: true; presence: true      |
| title         | string | null: false     |
| host_id         | int | null: false     |
| description | string | null: false; presence: true |
| rating | string |  |
| created_at | string | null: false |
| updated_at | string | null: false |
| available_start_date | date | null: false |
| available_end_date | date | null: false |
| lat | float | null: false |
| long | float | null: false |
| country | string | null: false |
| status | string | default: "pending", null: false |
| image_url | string | null: false |
* index on host_id

## Bookings
| __Column name__ | __DataTyoe__ | __Description__ |
|-------------|------------|------------|
| id         | int     | null: false; uniqueness: true; presence: true      |
| guest_id         | int     | null: false      |
| housing_id         | int | null: false     |
| check_in | date | null: false |
| check_out | date | null: false |
* index on guest_id
* index on housing_id