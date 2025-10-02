# Dream Lanka - Digital Marketplace Platform

Dream Lanka is a comprehensive digital marketplace platform built with ASP.NET Core Web API and Angular, designed to connect farmers, fishermen, and local shop owners directly with customers in Sri Lanka.

## 🚀 Features

### Core Functionality
- **Multi-role User System**: Customers, Vendors, Delivery Partners, and Admins
- **Product Management**: Browse, search, and manage products with categories
- **Order Management**: Complete order lifecycle from cart to delivery
- **Authentication**: JWT-based authentication with OTP verification
- **Multi-language Support**: English, Sinhala, and Tamil (planned)

### User Roles
- **Customers**: Browse products, place orders, track deliveries
- **Vendors**: Manage products, view orders, track earnings
- **Delivery Partners**: Accept deliveries, update status, track earnings
- **Admins**: Manage platform, approve users, handle disputes

## 🛠️ Technology Stack

### Backend (ASP.NET Core)
- ASP.NET Core 8.0 Web API
- Entity Framework Core with SQL Server
- JWT Authentication
- Swagger/OpenAPI documentation

### Frontend (Angular)
- Angular 17 with standalone components
- Bootstrap 5 for responsive design
- RxJS for reactive programming
- TypeScript for type safety

## 📋 Prerequisites

- .NET 8.0 SDK
- Node.js 18+ and npm
- SQL Server (LocalDB or full instance)
- Visual Studio 2022 or VS Code

## 🚀 Getting Started

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd DreamLanka
   ```

2. **Restore NuGet packages**
   ```bash
   dotnet restore
   ```

3. **Update connection string**
   - Open `src/DreamLanka.API/appsettings.json`
   - Update the `DefaultConnection` string to point to your SQL Server instance

4. **Create and seed the database**
   ```bash
   cd src/DreamLanka.API
   dotnet ef database update
   ```

5. **Run the API**
   ```bash
   dotnet run
   ```
   The API will be available at `https://localhost:7000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```
   The application will be available at `http://localhost:4200`

## 📁 Project Structure

```
DreamLanka/
├── src/
│   ├── DreamLanka.API/           # Web API project
│   │   ├── Controllers/          # API controllers
│   │   ├── Program.cs           # Application entry point
│   │   └── appsettings.json    # Configuration
│   ├── DreamLanka.Core/         # Domain models and DTOs
│   │   ├── Entities/           # Domain entities
│   │   └── DTOs/               # Data transfer objects
│   └── DreamLanka.Infrastructure/ # Data access layer
│       └── Data/               # DbContext and configurations
├── frontend/                   # Angular application
│   ├── src/
│   │   ├── app/
│   │   │   ├── core/          # Services, guards, interceptors
│   │   │   ├── features/      # Feature modules
│   │   │   └── shared/        # Shared components
│   │   └── assets/            # Static assets
│   └── package.json
└── DreamLanka.sln             # Solution file
```

## 🔧 Configuration

### API Configuration
- JWT settings in `appsettings.json`
- CORS configuration for Angular app
- Database connection string

### Frontend Configuration
- API base URL in services
- Bootstrap theme customization
- Multi-language support setup

## 🧪 Testing

### API Testing
- Use Swagger UI at `https://localhost:7000/swagger`
- Test endpoints with Postman or similar tools

### Frontend Testing
- Unit tests with Jasmine/Karma
- E2E tests with Cypress (planned)

## 📱 Demo Credentials

For testing purposes:
- **OTP Code**: `123456` (for any phone number)
- **Admin User**: Phone `0771234567`, OTP `123456`

## 🌐 Multi-language Support

The platform supports three languages:
- English (default)
- Sinhala (සිංහල)
- Tamil (தமிழ்)

Language switching is implemented in the header component.

## 🚚 Delivery Features

- Real-time order tracking
- Delivery partner assignment
- Status updates and notifications
- Earnings tracking for delivery partners

## 💳 Payment Integration

Planned payment methods:
- Cash on Delivery
- Credit/Debit Cards
- Digital Wallets
- Bank Transfers

## 📊 Admin Features

- User management and approval
- Product moderation
- Order monitoring
- Analytics and reporting
- Dispute resolution

## 🔒 Security Features

- JWT-based authentication
- Role-based authorization
- Input validation
- SQL injection prevention
- CORS configuration

## 📈 Performance Considerations

- Entity Framework optimizations
- Angular lazy loading
- Image optimization
- Caching strategies
- Database indexing

## 🚀 Deployment

### Backend Deployment
1. Publish the API project
2. Configure production database
3. Set up IIS or Azure App Service
4. Configure SSL certificates

### Frontend Deployment
1. Build the Angular app for production
2. Deploy to static hosting (Azure Static Web Apps, Netlify, etc.)
3. Configure API endpoints for production

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For support and questions:
- Email: support@dreamlanka.com
- Phone: +94 11 234 5678

## 🔮 Future Enhancements

- Mobile app development (React Native/Flutter)
- AI-powered demand prediction
- Advanced analytics dashboard
- Integration with local payment gateways
- Warehouse management system
- Export functionality for international markets

---

**Dream Lanka** - Connecting Sri Lankan producers with customers nationwide! 🇱🇰
