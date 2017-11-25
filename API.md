# Company
| Http Method | URI | Return code | Return type | Comments |
|---|---|---|---|---|
| GET | /api/companies | 200 | Collection of **Company** | Return an information about all companies |
| GET | /api/companies/:companyId | 200 | **Company** | Return an information about specific company |
| POST | /api/companies | 202 | | Create a new company |
| PUT | /api/companies/:companyId | 202 | | Update an information about specific company |
| DELETE | /api/companies/:companyId | 202 | | Delete specific company |

# Company
| Http Method | URI | Return code | Return type | Comments |
|---|---|---|---|---|
| GET | /api/users | 200 | Collection of **User** | Return an information about all users |
| GET | /api/users/:userId | 200 | **User** | Return an information about specific user |
| POST | /api/users | 202 | | Create a new user |
| PUT | /api/users/:userId | 202 | | Update an information about specific user |
| DELETE | /api/users/:userId | 202 | | Delete specific user |

# Company
| Http Method | URI | Return code | Return type | Comments |
|---|---|---|---|---|
| GET | /api/users | 200 | Collection of **User** | Return an information about all users |
| GET | /api/users/:userId | 200 | **User** | Return an information about specific user |
| POST | /api/users | 202 | | Create a new user |
| PUT | /api/users/:userId | 202 | | Update an information about specific user |
| DELETE | /api/users/:userId | 202 | | Delete specific user |

# Service
| Http Method | URI | Return code | Return type | Comments |
|---|---|---|---|---|
| GET | /api/services | 200 | Collection of **Service** | Return an information about all services |
| GET | /api/services/:serviceId | 200 | **Period** | Return an information about specific service |
| POST | /api/services | 202 | | Create a new service |
| PUT | /api/services/:serviceId | 202 | | Update an information about specific service |
| DELETE | /api/services/:serviceId | 202 | | Delete specific service |

# User + Company
| Http Method | URI | Return code | Return type | Comments |
|---|---|---|---|---|
| GET | /api/companies/:companyId/users | 200 | Collection of **UserCompany** | Retrieve all information about users assigned to specific company |
| GET | /api/companies/:companyId/users/:userId | 200 | **UserCompany** | Retrieve an information about the user assigned to specific company |
| POST | /api/companies/:companyId/users | 202 | | Create a new User and assign it to specific company |
| DELETE | /api/companies/:companyId/users/:userId | 202 | | Delete the mapping between specific company and specific user |

# User + Period
| Http Method | URI | Return code | Return type | Comments |
|---|---|---|---|---|
| GET | /api/users/:userId/periods | 200 | Collection of **UserPeriod** | Retrieve all user-periods of specific user |
| GET | /api/users/:userId/periods/:periodId | 200 | **UserPeriod** | Retrieve an information about specific period |
| POST | /api/users/:userId/periods | 202 |  | Create a new [Period] and assign it to specific user |
| DELETE | /api/users/:userId/periods/:periodId | 202 | | Delete the mapping between specific user and specific period |

# User + Service
| Http Method | URI | Return code | Return type | Comments |
|---|---|---|---|---|
| GET | /api/users/:userId/services | 200 | Collection of **Userservice** | Retrieve all user-services of specific user |
| GET | /api/users/:userId/services/:serviceId | 200 | **UserService** | Retrieve an information about specific service assigned to specific user |
| POST | /api/users/:userId/services | 202 |  | Create a new service and assign it to specific user |
| DELETE | /api/users/:userId/services/:serviceId | 202 | | Delete the mapping between specific user and specific service |
