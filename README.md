# InvenTrack Pro - Modern Inventory Management Platform

A comprehensive full-stack inventory management platform designed for retail and warehouse operations, featuring real-time stock tracking, invoice management, barcode generation, and detailed reporting capabilities with modern analytics.

## 🚀 Features

### Core Functionality
- **Product Management**: Complete CRUD operations for products with variants, categories, and brands
- **Inventory Tracking**: Real-time stock levels, low stock alerts, and stock management
- **Invoice System**: Create, manage, and track invoices with draft support
- **Barcode Generation**: Generate and print barcodes for products using JsBarcode
- **Category Management**: Organize products with categories and subcategories
- **Brand Management**: Track and manage product brands
- **Customer Management**: Maintain customer records and purchase history
- **User Authentication**: Secure admin authentication with JWT tokens
- **Reports & Analytics**: Comprehensive reporting with charts and data visualization using Recharts
- **Responsive Dashboard**: Modern, responsive UI built with React and Tailwind CSS

### Technical Highlights
- **RESTful API**: Well-structured API endpoints with proper error handling
- **Database**: MySQL with Sequelize ORM for robust data management
- **Image Upload**: Cloudinary integration for product images
- **Type Safety**: TypeScript implementation on the frontend
- **Modern UI**: Beautiful interface with Lucide React icons
- **Dark Mode Support**: Theme context for light/dark mode switching

## 📋 Tech Stack

### Frontend
- **React 18.3.1** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client
- **Tailwind CSS** - Utility-first CSS framework
- **Recharts** - Data visualization
- **Lucide React** - Icon library
- **JsBarcode** - Barcode generation
- **date-fns** - Date manipulation

### Backend
- **Node.js** - Runtime environment
- **Express 5.x** - Web framework
- **MySQL** - Database
- **Sequelize** - ORM
- **JWT** - Authentication
- **Bcrypt** - Password hashing
- **Cloudinary** - Image storage
- **Multer** - File upload handling
- **CORS** - Cross-origin resource sharing
- **Cookie Parser** - Cookie parsing middleware

## 🏗️ Project Structure

```
Inventory-system/
├── Client/                 # Frontend application
│   ├── src/
│   │   ├── components/    # Reusable React components
│   │   │   ├── common/   # Common components
│   │   │   ├── dashboard/# Dashboard-specific components
│   │   │   └── layout/   # Layout components
│   │   ├── context/      # React Context providers
│   │   │   ├── AuthContext.tsx
│   │   │   ├── InventoryContext.tsx
│   │   │   ├── ModalContext.tsx
│   │   │   └── ThemeContext.tsx
│   │   ├── functions/    # API integration functions
│   │   ├── pages/        # Page components
│   │   ├── styles/       # CSS stylesheets
│   │   ├── types/        # TypeScript type definitions
│   │   └── utils/        # Utility functions
│   └── package.json
│
└── Server/                # Backend application
    ├── src/
    │   ├── config/       # Configuration files
    │   ├── controllers/  # Route controllers
    │   ├── db/          # Database connection
    │   ├── middlewares/ # Express middlewares
    │   ├── models/      # Sequelize models
    │   ├── routes/      # API routes
    │   └── utils/       # Utility functions
    ├── ADMIN_API.md     # API documentation
    └── package.json
```

## 🚦 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- MySQL (v8 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Inventory-system
   ```

2. **Setup Backend**
   ```bash
   cd Server
   npm install
   ```

3. **Configure Environment Variables**
   
   Create a `.env` file in the Server directory:
   ```env
   # Database Configuration
   DB_HOST=localhost
   DB_USER=your_mysql_user
   DB_PASSWORD=your_mysql_password
   DB_NAME=inventory_db
   MYSQL_PORT=3306

   # Server Configuration
   PORT=3000

   # JWT Secret
   JWT_SECRET=your_secret_key_here

   # Cloudinary Configuration (for image uploads)
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ```

4. **Setup Frontend**
   ```bash
   cd ../Client
   npm install
   ```

5. **Configure Frontend Environment**
   
   Create a `.env` file in the Client directory:
   ```env
   VITE_API_URL=http://localhost:3000/api/v1
   ```

### Running the Application

1. **Start the Backend Server**
   ```bash
   cd Server
   npm run dev
   ```
   Server will run on `http://localhost:3000`

2. **Start the Frontend Development Server**
   ```bash
   cd Client
   npm run dev
   ```
   Frontend will run on `http://localhost:5173`

3. **Access the Application**
   
   Open your browser and navigate to `http://localhost:5173`

## 🔑 Default Admin Credentials

Upon first startup, a default admin account is created:
- **Phone**: `1234567890`
- **Password**: `admin123`

⚠️ **Security Notice**: Change the default password immediately after first login!

## 📚 API Documentation

Detailed API documentation is available in [ADMIN_API.md](Server/ADMIN_API.md).

### API Endpoints Overview

- `/api/v1/admin` - Admin authentication and management
- `/api/v1/products` - Product management
- `/api/v1/product-variants` - Product variant management
- `/api/v1/category` - Category management
- `/api/v1/subcategory` - Subcategory management
- `/api/v1/brands` - Brand management
- `/api/v1/customers` - Customer management
- `/api/v1/invoices` - Invoice management
- `/api/v1/invoice-items` - Invoice items management
- `/api/v1/invoice-drafts` - Draft invoice management
- `/api/v1/invoice-draft-items` - Draft invoice items management

## 📱 Key Pages

- **Dashboard** - Overview with statistics and charts
- **Products** - Manage products and variants
- **Categories** - Manage product categories
- **Sub-Categories** - Manage product subcategories
- **Brands** - Manage product brands
- **Stock Management** - Track and manage inventory levels
- **Invoices** - Create and manage sales invoices
- **Reports** - Generate and view analytical reports
- **Barcode** - Generate and print product barcodes
- **Users** - Admin user management

## 🛠️ Development

### Frontend Development
```bash
cd Client
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

### Backend Development
```bash
cd Server
npm run dev      # Start development server with nodemon
npm start        # Start production server
```

## 🔧 Database Models

The system includes the following main models:
- **Admin** - System administrators
- **Product** - Product information
- **ProductVariant** - Product variations (size, color, etc.)
- **Category** - Product categories
- **SubCategory** - Product subcategories
- **Brand** - Product brands
- **Customer** - Customer information
- **Invoice** - Sales invoices
- **InvoiceItem** - Invoice line items
- **InvoiceDraft** - Draft invoices
- **InvoiceDraftItem** - Draft invoice line items

## 🎨 Styling

The project uses Tailwind CSS for styling with custom configurations:
- Responsive design for all screen sizes
- Custom color schemes
- Dark mode support
- Modular CSS architecture in the styles directory

## 🔐 Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Protected API routes with middleware
- CORS configuration
- Cookie-based token storage
- Input validation and sanitization

## 🚀 Next Steps: AI Integration

The next phase of development will focus on integrating AI capabilities to enhance the inventory management system:

### Planned AI Features
- **Demand Forecasting**: Predict future product demand using historical sales data
- **Smart Reordering**: AI-powered suggestions for optimal reorder points and quantities
- **Price Optimization**: Dynamic pricing recommendations based on market trends
- **Anomaly Detection**: Identify unusual patterns in sales or inventory levels
- **Product Recommendations**: Suggest related products to customers
- **Inventory Optimization**: AI-driven insights for reducing overstock and stockouts
- **Sales Prediction**: Forecast future sales trends and patterns
- **Intelligent Reporting**: Natural language queries for generating custom reports
- **Automated Categorization**: AI-assisted product categorization and tagging
- **Chatbot Support**: AI assistant for inventory queries and basic operations

Stay tuned for AI-powered features that will take this inventory system to the next level!

## 📝 License

This project is licensed under the ISC License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For support and queries, please open an issue in the repository.

---

**InvenTrack Pro - Built with ❤️ for efficient inventory management**
