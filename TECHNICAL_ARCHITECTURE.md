# Bank CRM - Technical Architecture Document

## 1. Solution Structure

```
Eagle-CRM/
│
├── src/
│   ├── EagleCrm.Api/                    # Web API Project (ASP.NET Core)
│   │   ├── Controllers/
│   │   │   ├── CustomersController.cs
│   │   │   ├── AccountsController.cs
│   │   │   ├── LeadsController.cs
│   │   │   ├── ActivitiesController.cs
│   │   │   ├── ProductsController.cs
│   │   │   ├── CampaignsController.cs
│   │   │   ├── DocumentsController.cs
│   │   │   ├── ReportsController.cs
│   │   │   └── AuthController.cs
│   │   ├── Middleware/
│   │   │   ├── ExceptionHandlingMiddleware.cs
│   │   │   ├── RequestLoggingMiddleware.cs
│   │   │   └── PerformanceMonitoringMiddleware.cs
│   │   ├── Filters/
│   │   │   └── ApiExceptionFilterAttribute.cs
│   │   ├── Extensions/
│   │   │   ├── ServiceCollectionExtensions.cs
│   │   │   └── ApplicationBuilderExtensions.cs
│   │   ├── Program.cs
│   │   └── appsettings.json
│   │
│   ├── EagleCrm.Application/            # Application Layer (Business Logic)
│   │   ├── Services/
│   │   │   ├── CustomerService.cs
│   │   │   ├── AccountService.cs
│   │   │   ├── LeadService.cs
│   │   │   ├── ActivityService.cs
│   │   │   ├── ProductService.cs
│   │   │   ├── CampaignService.cs
│   │   │   └── DocumentService.cs
│   │   ├── Interfaces/
│   │   │   ├── ICustomerService.cs
│   │   │   ├── IAccountService.cs
│   │   │   └── ...
│   │   ├── DTOs/
│   │   │   ├── Customers/
│   │   │   │   ├── CustomerDto.cs
│   │   │   │   ├── CreateCustomerRequest.cs
│   │   │   │   ├── UpdateCustomerRequest.cs
│   │   │   │   └── CustomerSearchRequest.cs
│   │   │   ├── Accounts/
│   │   │   │   └── ...
│   │   │   └── ...
│   │   ├── Mappings/
│   │   │   └── MappingProfile.cs
│   │   ├── Validators/
│   │   │   ├── CreateCustomerValidator.cs
│   │   │   └── ...
│   │   └── Exceptions/
│   │       ├── NotFoundException.cs
│   │       ├── ValidationException.cs
│   │       └── BusinessRuleException.cs
│   │
│   ├── EagleCrm.Domain/                 # Domain Layer (Entities, Business Rules)
│   │   ├── Entities/
│   │   │   ├── Base/
│   │   │   │   ├── BaseEntity.cs
│   │   │   │   └── AuditableEntity.cs
│   │   │   ├── Customer.cs
│   │   │   ├── Account.cs
│   │   │   ├── Lead.cs
│   │   │   ├── Activity.cs
│   │   │   ├── Product.cs
│   │   │   ├── Campaign.cs
│   │   │   ├── Document.cs
│   │   │   ├── User.cs
│   │   │   └── Role.cs
│   │   ├── ValueObjects/
│   │   │   ├── Address.cs
│   │   │   ├── Money.cs
│   │   │   └── Email.cs
│   │   ├── Enums/
│   │   │   ├── CustomerStatus.cs
│   │   │   ├── AccountType.cs
│   │   │   ├── LeadStatus.cs
│   │   │   └── ActivityType.cs
│   │   └── Interfaces/
│   │       └── IRepository.cs
│   │
│   ├── EagleCrm.Infrastructure/         # Infrastructure Layer
│   │   ├── Data/
│   │   │   ├── EagleCrmDbContext.cs
│   │   │   ├── Configurations/
│   │   │   │   ├── CustomerConfiguration.cs
│   │   │   │   ├── AccountConfiguration.cs
│   │   │   │   └── ...
│   │   │   └── SeedData/
│   │   │       └── DatabaseSeeder.cs
│   │   ├── Repositories/
│   │   │   ├── Base/
│   │   │   │   └── Repository.cs
│   │   │   ├── CustomerRepository.cs
│   │   │   ├── AccountRepository.cs
│   │   │   └── UnitOfWork.cs
│   │   ├── Identity/
│   │   │   ├── ApplicationUser.cs
│   │   │   ├── ApplicationRole.cs
│   │   │   └── IdentityDbContext.cs
│   │   ├── ExternalServices/
│   │   │   ├── EmailService.cs
│   │   │   ├── SmsService.cs
│   │   │   ├── CoreBankingService.cs
│   │   │   └── DocumentStorageService.cs
│   │   ├── Caching/
│   │   │   └── CacheService.cs
│   │   └── Logging/
│   │       └── LoggerExtensions.cs
│   │
│   └── EagleCrm.Shared/                 # Shared Utilities
│       ├── Constants/
│       │   ├── ApiRoutes.cs
│       │   └── ErrorMessages.cs
│       ├── Helpers/
│       │   ├── EncryptionHelper.cs
│       │   ├── DateTimeHelper.cs
│       │   └── ValidationHelper.cs
│       └── Responses/
│           ├── ApiResponse.cs
│           └── PagedResponse.cs
│
├── tests/
│   ├── EagleCrm.UnitTests/
│   │   ├── Domain/
│   │   ├── Application/
│   │   └── Infrastructure/
│   │
│   ├── EagleCrm.IntegrationTests/
│   │   ├── Api/
│   │   └── Services/
│   │
│   └── EagleCrm.E2ETests/
│       └── Features/
│
├── docs/
│   ├── API/
│   └── Architecture/
│
├── scripts/
│   ├── database/
│   │   ├── migrations/
│   │   └── seed/
│   └── deployment/
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml
│
├── docker/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── docker-compose.override.yml
│
├── EagleCrm.sln
├── README.md
└── .gitignore
```

## 2. Technology Stack Details

### Backend Framework
- **ASP.NET Core 8.0**: Web API framework
- **C# 12**: Programming language
- **Entity Framework Core 8.0**: ORM for database access

### Database
- **SQL Server 2022**: Primary database (or PostgreSQL for cross-platform)
- **Redis**: Caching layer
- **Azure Blob Storage / AWS S3**: Document storage

### Authentication & Authorization
- **ASP.NET Core Identity**: User management
- **JWT Bearer Authentication**: API authentication
- **Role-Based Access Control (RBAC)**: Authorization

### API & Communication
- **RESTful API**: Primary API style
- **SignalR**: Real-time communications
- **Swagger/OpenAPI**: API documentation

### Validation & Mapping
- **FluentValidation**: Input validation
- **AutoMapper**: Object-to-object mapping

### Logging & Monitoring
- **Serilog**: Structured logging
- **Application Insights / ELK Stack**: Monitoring and analytics

### Testing
- **xUnit**: Unit testing framework
- **Moq / NSubstitute**: Mocking framework
- **FluentAssertions**: Assertion library
- **Testcontainers**: Integration testing with containers

## 3. Domain Models

### Customer Entity
```csharp
public class Customer : AuditableEntity
{
    public Guid CustomerId { get; set; }
    public string CustomerNumber { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime DateOfBirth { get; set; }
    public string Email { get; set; }
    public string Phone { get; set; }
    public Address Address { get; set; }
    public CustomerType CustomerType { get; set; }
    public CustomerSegment Segment { get; set; }
    public CustomerStatus Status { get; set; }
    public KYCStatus KYCStatus { get; set; }
    public RiskRating RiskRating { get; set; }
    public Guid? RelationshipManagerId { get; set; }
    
    // Navigation properties
    public User RelationshipManager { get; set; }
    public ICollection<Account> Accounts { get; set; }
    public ICollection<Lead> Leads { get; set; }
    public ICollection<Activity> Activities { get; set; }
    public ICollection<Document> Documents { get; set; }
}
```

### Account Entity
```csharp
public class Account : AuditableEntity
{
    public Guid AccountId { get; set; }
    public string AccountNumber { get; set; }
    public Guid CustomerId { get; set; }
    public AccountType AccountType { get; set; }
    public Guid ProductId { get; set; }
    public decimal Balance { get; set; }
    public string Currency { get; set; }
    public AccountStatus Status { get; set; }
    public DateTime OpeningDate { get; set; }
    public DateTime? ClosingDate { get; set; }
    public decimal InterestRate { get; set; }
    
    // Navigation properties
    public Customer Customer { get; set; }
    public Product Product { get; set; }
}
```

### Lead Entity
```csharp
public class Lead : AuditableEntity
{
    public Guid LeadId { get; set; }
    public string LeadNumber { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Email { get; set; }
    public string Phone { get; set; }
    public LeadSource Source { get; set; }
    public LeadStatus Status { get; set; }
    public int Score { get; set; }
    public Guid? AssignedToId { get; set; }
    public Guid? CampaignId { get; set; }
    public DateTime? ConvertedDate { get; set; }
    public Guid? ConvertedToCustomerId { get; set; }
    
    // Navigation properties
    public User AssignedTo { get; set; }
    public Campaign Campaign { get; set; }
    public Customer ConvertedToCustomer { get; set; }
    public ICollection<Activity> Activities { get; set; }
}
```

## 4. Database Schema

### Core Tables
- **Customers**: Customer master data
- **Accounts**: Account information
- **Leads**: Lead and prospect management
- **Opportunities**: Sales opportunities
- **Activities**: Calls, emails, meetings, tasks, notes
- **Products**: Product catalog
- **Campaigns**: Marketing campaigns
- **Documents**: Document metadata and links
- **Users**: System users
- **Roles**: User roles
- **UserRoles**: User-role mapping
- **Permissions**: Permission definitions
- **RolePermissions**: Role-permission mapping
- **AuditLogs**: Audit trail

### Relationship Tables
- **CustomerAccounts**: Customer-account relationships
- **LeadActivities**: Lead activities
- **CustomerActivities**: Customer activities
- **CampaignLeads**: Campaign-lead relationships
- **ProductCustomers**: Product-customer mappings

## 5. API Design Patterns

### RESTful Endpoint Structure
```
/api/v1/customers
  GET    /api/v1/customers              - List customers
  GET    /api/v1/customers/{id}         - Get customer
  POST   /api/v1/customers              - Create customer
  PUT    /api/v1/customers/{id}         - Update customer
  DELETE /api/v1/customers/{id}         - Delete customer
  GET    /api/v1/customers/{id}/accounts - Get customer accounts
```

### Response Format
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful",
  "errors": null,
  "timestamp": "2025-01-15T10:30:00Z"
}
```

### Error Response Format
```json
{
  "success": false,
  "data": null,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Email is required"
    }
  ],
  "timestamp": "2025-01-15T10:30:00Z"
}
```

## 6. Security Architecture

### Authentication Flow
1. User submits credentials
2. API validates credentials
3. Generate JWT access token and refresh token
4. Return tokens to client
5. Client stores tokens securely
6. Client includes access token in Authorization header
7. API validates token on each request
8. When access token expires, use refresh token to get new access token

### Authorization Strategy
- **Attribute-based**: Use `[Authorize(Roles = "Admin")]` on controllers/actions
- **Policy-based**: Define policies in Startup.cs
- **Resource-based**: Check ownership/access in service layer

### Data Encryption
- **At Rest**: Database encryption (TDE)
- **In Transit**: TLS 1.3
- **Sensitive Fields**: Field-level encryption for SSN, account numbers

## 7. Caching Strategy

### Cache Layers
1. **Application Cache** (In-memory): Frequently accessed, non-sensitive data
2. **Distributed Cache** (Redis): Shared cache across instances
3. **Database Cache**: Query result caching

### Cache Keys Pattern
```
customer:{customerId}
customer:accounts:{customerId}
lead:{leadId}
product:catalog
user:permissions:{userId}
```

### Cache Invalidation
- **Time-based**: TTL expiration
- **Event-based**: Invalidate on update/delete
- **Manual**: Clear cache endpoint (admin only)

## 8. Logging Strategy

### Log Levels
- **Trace**: Detailed diagnostic information
- **Debug**: Debugging information
- **Information**: General informational messages
- **Warning**: Warning messages
- **Error**: Error messages
- **Critical**: Critical failure messages

### Log Structure
```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "level": "Information",
  "message": "Customer created",
  "properties": {
    "customerId": "guid",
    "userId": "guid",
    "action": "CreateCustomer"
  },
  "exception": null
}
```

### What to Log
- All API requests/responses (sensitive data masked)
- Authentication attempts (success/failure)
- Authorization failures
- Business logic errors
- Database operations (errors only)
- External service calls
- Performance metrics

## 9. Error Handling

### Exception Hierarchy
```
Exception
├── BusinessException
│   ├── ValidationException
│   ├── NotFoundException
│   └── BusinessRuleException
├── SecurityException
│   ├── UnauthorizedException
│   └── ForbiddenException
└── InfrastructureException
    ├── DatabaseException
    └── ExternalServiceException
```

### Global Exception Handler
- Catch all unhandled exceptions
- Log exception details
- Return appropriate HTTP status code
- Mask sensitive information in production
- Provide error ID for tracking

## 10. Performance Optimization

### Database Optimization
- **Indexing**: Strategic indexes on frequently queried columns
- **Query Optimization**: Use EF Core query optimization techniques
- **Pagination**: Always paginate large result sets
- **Eager Loading**: Load related entities when needed
- **Projection**: Select only required fields

### API Optimization
- **Response Compression**: Gzip/Brotli compression
- **Caching Headers**: ETag, Last-Modified
- **Rate Limiting**: Prevent abuse
- **Async/Await**: Non-blocking I/O operations

### Frontend Optimization
- **Code Splitting**: Lazy load modules
- **Bundle Optimization**: Minimize and compress
- **CDN**: Serve static assets from CDN
- **Image Optimization**: Compress and lazy load images

## 11. Testing Strategy

### Unit Tests
- **Coverage Target**: 80%+
- **Test Categories**: Domain logic, Services, Utilities
- **Mocking**: External dependencies (database, services)

### Integration Tests
- **API Tests**: Test API endpoints end-to-end
- **Database Tests**: Test repository and data access
- **Service Tests**: Test service integration

### Test Data Management
- **Test Fixtures**: Reusable test data
- **Test Isolation**: Each test is independent
- **Database Seeding**: Seed test data before tests
- **Cleanup**: Clean up after tests

## 12. Deployment Architecture

### Environments
- **Development**: Local development
- **Staging**: Pre-production testing
- **UAT**: User acceptance testing
- **Production**: Live environment

### Deployment Process
1. Build application
2. Run tests (unit, integration)
3. Build Docker image
4. Push to container registry
5. Deploy to environment
6. Run database migrations
7. Health check
8. Smoke tests

### Infrastructure Components
- **Load Balancer**: Distribute traffic
- **Application Servers**: Host API application
- **Database Servers**: Primary and replica
- **Cache Servers**: Redis cluster
- **Storage**: Blob storage for documents
- **CDN**: Content delivery network

## 13. Monitoring & Observability

### Application Metrics
- Request rate
- Response time
- Error rate
- Active users
- Database query performance

### Infrastructure Metrics
- CPU usage
- Memory usage
- Disk I/O
- Network I/O
- Database connections

### Alerts
- High error rate (> 5%)
- Slow response time (> 1s)
- Database connection pool exhaustion
- Disk space low
- API rate limit exceeded

## 14. Backup & Recovery

### Backup Strategy
- **Database**: Full backup daily, transaction log backup hourly
- **Documents**: Incremental backup daily
- **Configuration**: Version controlled in Git

### Recovery Objectives
- **RTO (Recovery Time Objective)**: 4 hours
- **RPO (Recovery Point Objective)**: 1 hour

### Backup Storage
- **Primary**: Cloud storage (Azure/AWS)
- **Secondary**: Off-site backup
- **Retention**: 30 days for daily, 1 year for monthly

---

**Document Version**: 1.0  
**Last Updated**: January 2025

