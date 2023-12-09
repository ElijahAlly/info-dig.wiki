Below are the database and server designs for the various components of [info-dig.com](https://info-dig.com)

***

### To implement in the future (ordered by priority): 
###### DB backups:
> * Ensure that backup files are not only being created, but are also valid. Regularly test restoring from backup to confirm that the process works correctly.
> * For added security, store backups offsite (like in cloud storage, or multiple devices) to protect against local hardware failures.

###### Something Else:
> * ...

***


## Database Design

#### Statements Table
| Column Name | Data Type | Description | Unique | Required | Default Value |
|-------------|-----------|-------------|--------|----------|---------------|
| statement_id | Integer (Primary Key) | Unique identifier for each statement | false | true | None |
| user_id | Integer (Foreign Key) | Identifier for the user who posted the statement | false | true | None |
| content | Text | The actual statement | false | true | None |
| context | Text | Additional context or description | false | false | None |
| public_rating | Enum ('Proven_Truth', 'In_Question', 'Not_True') | Public rating of the statement | false | false | 'In_Question' |
| our_rating | Enum ('Proven_Truth', 'In_Question', 'Not_True') | Our rating of the statement | false | false | 'In_Question' |
| created_at | Timestamp | Creation date and time | false | true | Current Timestamp |
| updated_at | Timestamp | Last update date and time | false | true | Current Timestamp |

#### Proposals Table
| Column Name | Data Type | Description | Unique | Required | Default Value |
|-------------|-----------|-------------|--------|----------|---------------|
| proposal_id | Integer (Primary Key) | Unique identifier for each proposal | true | true | None |
| user_id | Integer (Foreign Key) | Identifier for the user who created the proposal | false | true | None |
| title | Text | Title of the proposal | false | true | None |
| description | Text | Detailed description of the proposal | false | true | None |
| status | Enum ('Under_Review', 'Rejected', 'Active', 'Completed') | Status of the proposal | false | false | 'Under_Review' |
| yeas | Integer | Number of affirmative votes | false | true | 0 |
| nays | Integer | Number of negative votes | false | true | 0 |
| created_at | Timestamp | Creation date and time | false | true | Current Timestamp |
| updated_at | Timestamp | Last update date and time | false | true | Current Timestamp |

#### Campaigns Table
| Column Name | Data Type | Description | Unique | Required | Default Value |
|-------------|-----------|-------------|--------|----------|---------------|
| campaign_id | Integer (Primary Key) | Unique identifier for each campaign | true | true | None |
| organization_id | Integer (Foreign Key) | Identifier for the organization running the campaign | false | true | None |
| title | Text | Title of the campaign | false | true | None |
| description | Text | Detailed description of the campaign | false | true | None |
| status | Enum ('Under_Review', 'Rejected', 'Active', 'Completed') | Status of the campaign | false | false | 'Under_Review' |
| goal_amount | Decimal | Funding goal for the campaign | false | true | 0.00 |
| current_amount | Decimal | Current amount raised | false | true | 0.00 |
| start_date | Date | Start date of the campaign | false | true | None |
| end_date | Date | End date of the campaign | false | false | None |

#### Users Table
| Column Name | Data Type | Description | Unique | Required | Default Value |
|-------------|-----------|-------------|--------|----------|---------------|
| user_id | Integer (Primary Key) | Unique identifier for each user | true | true | None |
| email | Text | User's email address | true | true | None |
| phone_number | Text | User's phone number | true | false | None |
| email_verified | Boolean | Flag indicating if the email is verified | false | true | false |
| phone_verified | Boolean | Flag indicating if the phone number is verified | false | true | false |
| auth_token | Text | Token used for authentication | true | true | None |
| created_at | Timestamp | Creation date and time | false | true | Current Timestamp |
| updated_at | Timestamp | Last update date and time | false | true | Current Timestamp |

#### Organizations Table
| Column Name | Data Type | Description | Unique | Required | Default Value |
|-------------|-----------|-------------|--------|----------|---------------|
| organization_id | Integer (Primary Key) | Unique identifier for each organization | true | true | None |
| name | Text | Name of the organization | true | true | None |
| description | Text | Brief description of the organization | false | false | None |
| contact_email | Text | Contact email for the organization | true | true | None |
| contact_phone | Text | Contact phone number for the organization | true | false | None |
| created_at | Timestamp | Creation date and time | false | true | Current Timestamp |
| updated_at | Timestamp | Last update date and time | false | true | Current Timestamp |


## API Endpoints

##### Statements API
- `GET /statements`: Retrieve all statements.
- `POST /statements`: Create a new statement.
- `GET /statements/{id}`: Retrieve a specific statement.
- `PUT /statements/{id}`: Update a specific statement.
- `DELETE /statements/{id}`: Delete a specific statement.

##### Proposals API
- `GET /proposals`: Retrieve all proposals.
- `POST /proposals`: Create a new proposal.
- `GET /proposals/{id}`: Retrieve a specific proposal.
- `PUT /proposals/{id}`: Update a specific proposal.
- `DELETE /proposals/{id}`: Delete a specific proposal.

##### Campaigns API
- `GET /campaigns`: Retrieve all campaigns.
- `POST /campaigns`: Create a new campaign.
- `GET /campaigns/{id}`: Retrieve a specific campaign.
- `PUT /campaigns/{id}`: Update a specific campaign.
- `DELETE /campaigns/{id}`: Delete a specific campaign.

##### Users API
- `POST /users`: Create a new user.
- `GET /users/{id}`: Retrieve a specific user.
- `PUT /users/{id}`: Update a specific user.
- `POST /users/validate-email`: Send an email validation request.
- `POST /users/validate-phone`: Send a phone number validation request.

##### Organizations API
- `GET /organizations`: Retrieve all organizations.
- `POST /organizations`: Create a new organization.
- `GET /organizations/{id}`: Retrieve a specific organization.
- `PUT /organizations/{id}`: Update a specific organization.