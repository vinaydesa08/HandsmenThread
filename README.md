
# HandsMen Threads
### Elevating the Art of Sophistication in Men's Fashion

A Salesforce CRM project designed to streamline customer management, order processing, inventory tracking, and marketing operations for a premium men's fashion business.

---

## 1. Project Overview

HandsMen Threads is a Salesforce CRM solution developed to manage the business operations of a premium men's fashion brand offering bespoke tailoring and personalised styling.

The application centralises customer, product, order, inventory, and marketing campaign information while automating important business processes through Salesforce Flow and Apex.

## 2. Project Objectives

- Centralised customer and order management.
- Automated order confirmation emails.
- Inventory monitoring and low-stock alerts.
- Automated customer loyalty status updates.
- Role-based access control.
- Improved order processing and stock management.

## 3. Technologies and Salesforce Features Used

- Salesforce CRM
- Salesforce Lightning App
- Custom Objects and Fields
- Object Relationships (Lookup and Master-Detail)
- Validation Rules
- Salesforce Flow
- Email Templates and Email Alerts
- Profiles, Roles and Permission Sets
- Apex Triggers and Apex Classes
- Batch Apex and Scheduled Apex

## 4. Salesforce Data Model

The project contains five custom Salesforce objects:

1. HandsMen Customer
2. HandsMen Product
3. HandsMen Order
4. Inventory
5. Marketing Campaign

### A. Object and Field Dictionary

The Object and Field Dictionary documents the custom objects, field labels, API names, data types, relationships, and field descriptions.

[View Complete Object and Field Dictionary and Project Documentation](HandsMen-Threads-Documentation.docx)

Refer to Appendix A (pages 10–12) in the documentation.

## 5. Automation and Business Logic

### Salesforce Flow
- Order Confirmation Flow
- Stock Alert Flow
- Loyalty Status Update Flow (Scheduled)

### Apex Implementation
- OrderTrigger
- OrderTriggerHandler
- OrderTotalTrigger
- StockDeductionTrigger
- InventoryBatchJob

The Apex implementation handles order quantity validation, automatic order total calculation, stock deduction, and scheduled inventory restocking.

## 6. Security Implementation

- Platform 1 Profile
- Sales, Inventory and Marketing Roles
- Permission_Platform_1 Permission Set
- Object-level access configuration

## 7. Project Execution Screenshots

The following folder contains screenshots demonstrating the Salesforce application configuration, implementation, and execution.

[View All HandsMen Threads Execution Screenshots](Handsmen%20Screenshots/)

## 8. Testing

The project features were manually tested, including:

- Order amount validation.
- Inventory quantity validation.
- Customer email validation.
- Order quantity validation through Apex.
- Order confirmation email automation.
- Low-stock email alerts.
- Scheduled loyalty status updates.
- Batch inventory restocking.
- Permission set access verification.

## 9. Future Enhancements

- Customer chatbot for order-related queries.
- AI-based personalised styling recommendations.
- Customer portal or mobile application.
- Payment and messaging service integration.

## 10. Complete Project Documentation

The complete project report includes the project overview, requirements, data model, implementation details, security configuration, automation, Apex code listings, testing results, and appendices.

[Open HandsMen Threads Project Documentation](HandsMen-Threads-Documentation.docx)

---

**Project:** HandsMen Threads – Elevating the Art of Sophistication in Men's Fashion

**Platform:** Salesforce CRM

**Developed by:** Desa Vinay
