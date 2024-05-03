### Dynamics 365
* Microsoft Dynamics 365 is an enterprise business suite by Microsoft.

### Microsoft Dynamics 365 CRM - Customer Relationship Management

* Microsoft Dynamics 365 (CRM) is a Enterprise Business Solution by Microsoft.

* **It includes:**

1. Microsoft Dynamics 365 For **Sales** to help companies improve Sales.
2. Microsoft Dynamics 365 For **Customer Service** to help companies improve their customer support & experience.
3. Microsoft Dynamics 365 For **Project Service Automation** for managing end to end projects and
4. Microsoft Dynamics 365 For **Field Service** to manage Mobile workforce of the companies.

### Microsoft Dynamics 365 For Sales
* Microsoft Dynamics 365 is designed to support the sales process from acquiring a new lead through the close of a sale. CRM has a place to store the contact information for new leads, a place to track the follow-up communications (such as Phone Calls, Emails, and Appointments), and the ability to qualify a Lead into an Account, Contact, and Opportunity.

* **Terminologies:**

1. **Account**: Organization; Includes Customer, Vendor, Partner, Affiliate or Other.
2. **Contacts**: Individual; Associated with maximum one account (through contact form).
3. **Leads**: Prospect (Potential Customer/ Potential Sale).
4. **Opportunities**: Potential Sale (Created when lead is almost ready to buy product or service).
5. **Quote**: Document for customer/prospect; Contains information about Product, Quantity, Pricing, Payment terms and other important details.
6. **Order**: Confirmation from customer/ prospect on buying a product.
7. **Invoices**: Document containing billing information.
8. **Competitors**: Information about competitors. So that you can keep track of them and win.
9. **Sales literature**: Centralized repository for sales related documents. Contains Brochures, Product Guides, Competitors information, Pricing and Discounts, Sales documents, etc.
10. **Product Catalog**: Collection of Products and their pricing information.
11. **Goals**: Used to keep track of progress on achieving target revenue.
12. **Goal Metrics**: Explains how the goal number or figure I measured.

* **Process Flow:**

Step 1: **Capture Lead** - Create Lead.

Step 2: **Account Creation** - Information captured of a company or company details become Account after lead qualification process.

Step 3: **Contact Setup** - Information captured of an individual in a lead becomes Contact after lead qualification process.

Step 4: **Opportunity management** - Once Lead shows interest in product and ask for more information Qualify the lead. Now the Lead becomes an Opportunity.

Step 5: **Product Catalog** - Add all the information about products and their pricing.

Step 6: **Quote Management** - Create Sales Quote.

Step 7: **Order Management** - Once the customer accepts everything mentioned in Sales Quote and confirms, convert quote to order.

Step 8: **Close Opportunity**.

Step 9: **Invoice Management** - Create Sales Invoice and send it to the customer.

Step 10: **Sales Business Process** - Business can define a process flow so that sales user will follow the guided process without any confusion.


![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/058b9f2e-742b-4eaf-816a-9ace45592f93)


* **Earlier**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/9332b293-3d30-43b7-a50c-2dfacf14a608)

* **Now**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/5c3f69cb-7d97-44f0-8166-7f38b50863e3)

* Common Data Service - Create Entities, Attributes, Relationships

* It created a common data service model. Common data service model is nothing, but you can create these entities and attributes relationships.
* All these data models you can build directly from the UI. It carved Powerapps out of dynamics 365 We have two applications called Dynamics 365 apps and power apps.
* So Dynamics 365 apps are those apps that are built by Microsoft such as sales application, marketing application and customer service application and also ERP applications also.
* But in case of power apps, you can build your own applications, so you just get the CDS platform. It is your responsibility to build functionality based on the components given in the common data service.
* Of course, power apps can be connected to custom data sources.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/691f415d-0951-46cd-a919-9c1d2d0bb3f2)

* for example, you can build power apps even from the any data source, such as even a spreadsheet or even a SQL Server or any other database. So that is a different concept. I'll explain that later on.

* But for now, just understand power apps can be connected to Common Data Service and Dynamics 365 apps also use common data service.
* So I would like to repeat this - 
1. Dynamics 365 apps and power apps use common data service as data platform.
2. Common data service(CDS) can be modified as per business needs without writing any code. So you can create a tables and relationships, as I said earlier.

### Power Platform Admin Center - Environment
* https://admin.powerplatform.microsoft.com/
* With power platform admin center, you can create instances, you can manage your resources and you can do a little bit of integrations, right?
* So you can do very high level activities by using this admin center.
* Every organization is going to have many environments.

### What is Environment?
* A Power Platform environment is a space to store, manage, and share your organization's business data, apps, chatbots, and flows.
* It also serves as a container to separate apps that might have different roles, security requirements, or target audiences. 
* One environment can have many solutions, and one solution can be imported to many environments.

* Create new Environment
* Create & Save
* Open that Instance
* So this is going to be your environment URL, right click on this environment URL here. Then you are redirected to this sub page where you see all the dynamic c65 apps and also you find some of the pre-built apps are built by Microsoft and which are available only in the trial version because we have chosen these apps as well while creating the trial.

* Power apps will open - Open Dynamics 365 custom.
* As you can see the options left side called sitemap too.
* Try to play with Accounts & Contacts.

### Introduction to Dynamics 365
* Dynamics 365 is a common brand name given to both CRM and ERP offerings by Microsoft.

### CRM

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/23b7a88f-af97-4fd4-814e-0272bc1808a9)

* CRM stands for Customer Relationship management.
* Those functions within the company that deal with the customers store customer data or that interact with the customer.
* So those modules within the organization are called customer relationship management modules, and we also call it as customer engagement.
* So customer engagement, customer relationship management, both are like synonyms.
* So these modules deal with customer data and the goal of these modules is to drive customer satisfaction.

* So for example, sales module, customer service, module, marketing module, or to maintain the customer relationships, we use customer relationship management software.So in the market, you might have seen a lot of competitors such as Salesforce, SAP CRM or Oracle CRM. So from Microsoft we have Dynamics 365, which is built on common data service.

* **Example**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/6c0efc50-dc32-40b2-9611-4d4d72fa18cb)

* So if you carefully see even in the sales module, customer service module marketing module, we store customer data. I'll give you an example of let's say there is a bank, So bank can use CRM software for these scenarios.
* For example, Contoso Bank can build marketing application to manage leads and to send out emails and offers. Then they are going to choose a marketing module of dynamics 365. or Contoso Bank can build a sales application that processes credit card applications like for example, credit card applications, approvals, communication mechanism and the back end integrations.
* So this could be a classic example of using sales module of dynamics 365 In a similar way, Contoso Bank can deploy support software to manage the issues of customers so that customers can raise the tickets or incidents. So in this scenario, Contoso Bank can use service module of dynamics 365.

### ERP

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/7d9dcda9-4ad1-4d0e-afd8-2399ed209bcd)

* So the ERP stands for Enterprise Resource Planning.
* Again, this is very generic keyword.
* It is not Microsoft specific keyword. This is in fact industry specific keyword.
* Typically ERP also includes those modules that don't interact with the customers.
* For example, think about finance module. So in the finance module you don't interact with the customers directly or you don't store the customer data. Of course we store the invoices, we might store the orders, but it is not our primary customer data.
* I can give you another example of HR in the module. You don't need to store customer data or customer interactions, so all these modules are considered to be part of ERP.

* **CRM Modules**
1. Sales
2. Customer Service
3. Field Service
4. Marketing

* **ERP Module**
1. HR
2. Finance
3. Supply Chain Management
4. Commerce

### CDS
* It’s a core part of many of Microsoft’s cloud applications.
* Common Data Service lets you securely store and manage data that's used by business applications. Data within Common Data Service is stored within a set of entities. An entity is a set of records used to store data, similar to how a table stores data within a database.

* The Common Data Service (CDS) is a cloud-based, low-code Data Service AND App Platform. The advantage of this ecosystem that Microsoft has built up is that through the Common Data service, you can leverage the security and connectivity that is embedded in all Microsoft services.


* **What is the difference between common data service and Dataverse?**
* The core functionality didn't change - Dataverse does the same thing that CDS did; but, some of the terminology in Dataverse was updated to "be more intuitive and make its usage more productive", with these updates being rolled out across Microsoft Power Platform.

### Power Platform.

* Power platform is ecosystem of Ford products.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/b379b7c0-a008-4967-bb39-cb7887b799a6)

1. Power Apps & Dynamics 365(CDS) - we have Power Apps and Dynamics 365, which is powered by common data service.
2. Power Automate -  this is also another product from Microsoft, formerly Microsoft Flow, and this is used to build our workflows and to build even integrations. For example, if you want to transfer data from one application to the other application so you can use power automate. So this has triggers, this has actions. Even complex business logic can be automated by using power automate.
3. Power BI - Power BI You might probably know this is one of the most popular products of Microsoft and it is used for reporting and business intelligence. So this is again a SaaS tool. It is cloud only software so we can integrate our data from power apps and Dynamics 365 or CDS database and build a complex reports with the tools that are available inside Power BI.
4. Power Virtual Agents - This is for building the bots. For example, the bots can be used inside the chat window so that you can talk to customers. You can configure those bots as well as this picture shows you that, you know, these products work together and they leverage common data service in the back end.

* we also have something called AI Builder. We'll discuss this later and we have data connectors. We can integrate with other applications using data connectors, and we also use Office 365 and Azure along with the Common Data Service. So together all these products we consider as Microsoft Power platform, you just need to have this rough idea on this keyword.

### Model-driven Vs Canvas Apps

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/7b6427e1-134a-4621-b406-ce7d5a7bc8c5)

* Model driven means you don't have full control over the UI. Of course you can customize the UI and you also get the default or standard UI, which is very good for most of the applications.

### Introduction to Model Driven Apps

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1ac1157b-3023-479c-a736-0e1259f350bc)

* if you want to open the list of apps or can see CDS, there are several ways
1. home.dynamics.com
2. make.powerapps.com

* **What is the benefit of building a model-driven app?**
* The benefits of building a model-driven app are component-focused design, no code required, complex responsiveness with similar UI across multiple devices, and apps can be distributed as solutions.

### Power Platform Admin Center
* admin.powerplatform.com

### Introduction to Dataverse (Formerly known as CDS)
* **Terminology changes in Dataverse**
* Microsoft has updated the terminology. Common Data Service (CDS) has been renamed to Microsoft Dataverse
* There are no more entities, attributes, records, etc. Here is a list of all the terminology updates:

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/22c1d389-8a9b-40c4-b8eb-09cd9473d656)

*  Components of Dataverse

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/ced0c06b-9ac4-4716-a00a-8e60f3756ff2)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e729e60d-ca63-4ee3-a768-3cf081403cae)

### Solutions/common data service solution.
* A solution is a group of configurations or customizations of common data service components.
* Solutions are used to transport apps and components from one environment to another or to apply a set of customizations to existing apps.
* A solution can contain one or more apps as well as other components such as site maps, tables, processes, web resources, choices, flows, and more.
* The purpose or main use of a solution is if you have multiple instances.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/0a208c40-d740-4a17-8b6f-237dcfe283de)

* So let's say you have done your customizations on development and instance and you want to migrate all those customizations or all those changes to those entities, to the new environment, let's say production.
* So then we export the solution. So solution is kind of a file here. Okay?
* So you will get a physical file of our customized components and you export from the dev environment, you import that into the production environment.
* So in that way we migrate the customizations that we do in one environment to the others. So this is what we do during the deployment.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/caa3e653-abab-44e1-b1d1-1275c0244d87)

* What does Solution Contain?

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/17cbbb5b-1778-43f9-b8c9-148f29708b14)

* Security - security related stuff like security roles and other security configurations
* Settings - like system settings. We have like date settings and language settings, the number settings, right email settings.
* Source Code - source code that you build like plugins.
* Plugins are nothing but custom code that you write to extend the behaviour of the platform and custom workflows also, so you can extend the workflows which are there in the dynamics 365 slash power apps and 
* also we have JavaScript that you can write and html also we have so we have a lot of custom code that you can write to extend the business logic of the product. Even that can be part of your solution. 
* So you don't need to do these things on in every environment. So you do it in one environment like dev and you migrate it to all other environments during the deployment process.

* Types of Solution
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d8e9d59a-a032-426e-a966-7363abbf90ba)

* Default Solution - So a default solution is the solution that is there in each environment or each instance. So this is the solution that is given each instance. So within the default solution it will have all the customizable components of common data service.
* Contains all components of CDS.
* Components are customizable.
* Can be used in managed & unmanaged Solutions.

* Creating Solution and Publisher
* To create a solution, we need one component called publisher.

* **Tips**
1. Don't customize the default solution directly.
2. Always create a new solution before you begin the project.

* So before you create a custom solution, we use an entity called Publisher.

* **Publisher**
* 

1. A publisher is nothing but the profile of the company owning the solution.
* So, for example, let's say in this one for our case study, Northwind is going to build the solution, right? You know, for themselves. So here Northwind profile is publisher. Okay, so profile of the company is nothing but like the company name, the company address and other contact details and event description.
2. Each solution requires a solution publisher. Otherwise you cannot create a solution.
3. Publisher provides a common customization prefix and the option value prefix.

* Creating a Model-Driven app

* A model driven app provides a user interface for your tables in the dataverse(CDS)
* The advantage of model driven app is that it provides a consistent UI for all the tables inside your Dataverse or CDS. So it provides rich components and functional focused, unified interface even for your custom entities as well.
*  Another advantage is these apps support responsive UI, which means that you can access the same app across devices which are having different form factors. And another benefit is it provides a robust design capability and obviously you can also extend the model driven app by using customizations and configurations and you can also add custom HTML as well.
* Go to make.powerapps.com
* Create App

* Command Bar in Modern App Designer
* **Types**
1. Main Grid
2. Main Form
3. Sub grid View
4. Associated View

* Go to Power Apps - Accounts - Edit Command Bar - After edit or add then save & Publish & to test go to app & refresh the app.
* In Action Tab while add command - Regarding Formula - Launch("https://google.com") - so when it gets a click this works.

### Customizing an Existing Table
* you have two options to customize the entity, whether you can customize the existing entity, which is already part of common data service, or you can create a brand new custom entity.
* An entity has a set of attributes which are nothing but a table and table column. So each attribute represents a data item of particular type, we call it as a data type also.

### Datatypes
1. Single line of text - Simple text in a single line
2. Multiple line of text - Ex - Store Description
3. Whole Number - Integer Value
4. Currency - Store Monetary values - CDS supports multiple currencies. So we have currency conversion also and currency symbol also.
5. Auto Number - Design the custom Auto Number
6. Option set & Global Option set - Picklist - Dropdown list - Global Option set = Country
7. Two Options - Radio Button
8. Look-up - Foreign key to other record
9. Image
10. File

* **Customize**
1. Go to Solutions - select he solution you created 
2. You can the no. of tables shows there.
3. Select any 1 table - Account
4. Then go to columns & add new column
5. Go to app - Go to that table - Account - Go any name coz all forms are same in all name.
6. EG - I selected Datum Name - in that you'll get multiple forms - check particular form name - which is also account
7. again go to solutions - Select that form & drag that column wherever you want.

### Creating Custom Table


* ![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/2d384396-31a0-4904-948f-4c460487454e)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e3ea198e-d252-4a93-afb5-d36673c0aa78)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/c0be05ba-7690-43e4-9542-8219febde158)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/170da134-b1df-4b28-bcf7-7800c81981eb)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/b8ca668a-5029-428f-8210-08931b9b89dd)


* Here we have enable attachments. Attachment is nothing, but you have the ability to attach files to this record. And remember, all these files are stored within the dataverse.
* So if you enable this functionality.It is not SharePoint integration. Okay, so that is different than this one. So if you enable this, the users can attach files to the expense request. And the downside of this is those files are stored within the Dataverse database.
* So it consumes your, the limited space available in your Dataverse So you have to be aware of that.
* And the other alternative is in most scenarios we enable SharePoint integration or OneDrive integration.So that we don't want to consume the database capacity of Dataverse.

* **SharePoint Integration**
* SharePoint Server integration enables document management capabilities in Dynamics 365 for Customer Engagement. There are two aspects to SharePoint Server integration: Setting up SharePoint integration. A system administrator sets up a SharePoint Server environment.

* **Primary Column**
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/09c04f07-8e57-4660-b654-6b45a136ef74)

* Put Primary Column name - So primary column, as I said, is a face of that table which is used to identify from the user interface.
* So the primary column is nothing, but you can set this as one of the columns.
* For example, if you go to. So if you go to our requirement document, we need to create these fields on the expense request, for example. Title description. Total amount. Right?
* So we will be creating custom columns or custom attributes within that table, right? So among this you can designate one attribute as its primary column.
* So I'm going to keep title as primary column because this is more appropriate here.
* So what exactly is primary column? - Primary column is nothing, but it's like a face of that record.
* Again, don't confuse this primary column with primary key. Primary key is your database property, guys. It's a database table property.
* So, for example, every table should have a primary key, right? So that is the primary key. So Microsoft by default creates that. You don't need to create it. So don't worry about the primary key. In fact, I'll show you the primary key later on. So by looking at the title, we can say, okay, this is the expense request.

* **Example**
* So I'll give you one other example. If you are creating a custom table called credit card, okay, so you want to store credit cards and so you have to create a table, right? So what is the most likely field that you designate as primary column? Is it a credit card number? Is it name on the credit card or is it cvv or date? Right. So most likely it would be either credit card number or name on the credit card. Right. So that is the primary column.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/63f7e830-294b-4647-9cbd-639d18c3db17)
* if you are curious, if you want to know the primary key, you can identify the primary key here. Okay. Here you see expense request. The name is nw_ExpenseRequestID. This data type is unique identifier, which is nothing but globally unique identifier, which is the 32 digit hexadecimal number. So you don't need to worry about it because system automatically creates it. So whenever you create a new record, a primary key of that record is automatically created, right?

* **Forms**
* System creates some basic forms. Go to forms.

* You go to Main and here you see the default form. This is the default form created by the system when you create a new table.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/46c68ed6-df6a-428a-9146-e1cfbcf66dec)

* **Adding Tables to the Application**

* Going back to the solution now, go back to the home page of make.powerapps.com. And in order to customize the app, you have to first go to the apps here. Write and locate expense app. And click on edit here. 
* Click new page from site map, select existing app. Publish Play.

* **Creating Attributes**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d71e8d03-a907-40c7-8f9d-2b3e215d2338)
* **Expense Request**

1. Title - Already created as primary column.
2. Description - Need to create
3. Total Amount - Would be calculated from Item Amount from Expense Item Table which is yet to be created. (So Skipping)
4. Client - We store customer companies in account entity, so we already have account entity, so we don't need to create that, but we have to relate account entity to expense request, which is discussed in the relationships. (So Skipping)
5. Created on - If you go back to the list of attributes/Columns you see created on here. This is one of the default attributes which you will get when you create the entity.
6. Approval Date - Need to create - check datatype

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/219e3dfe-a2a7-4dd1-8258-a1edfd29a7eb)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/0206c62f-8c2d-4f83-902d-9fdc13a1cd69)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/5e8a4c5c-04bc-42fb-9352-5cdab52dc0c0)

7. Status - It is a kind of picklist. So within the list of attributes, there are two attributes called status and status reason. So these two attributes are given by the product so that you can handle the status of the record, but which one you customize. That is the question.
* First, you need to understand status and status reason. There is some hierarchy between status and status Reason. These two attributes are kind of related. If you open the status, let's see what kind of values we have. Edit We have active, inactive. Okay, and let us open the status reason. So here also we have active inactive, which is like this. So status is related to status reason.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/92f5e7d5-2a0f-486b-9090-5f5f05a43256)

* Now go to Statusreason attributes and edit and add active ones & inactive ones an save.
* Go to app & Add those attributes and created a record or row.

### Form Structure

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/288d7906-6df2-4a88-8b53-9bb19505ce02)

* to add new things on forms, add component on that form. Use properties and all to set. & then you can drag attributes/columns into that.

### New Table
* Add new table from powerapps - solutions - add
* Add columns
* add all columns to forms & can design by own to by using site map add tabs
* Save & go to powerapps - apps - add table - existing & then publish.
* go to app & hard refresh ctrl * F5. & add record.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/dbb2896c-5f48-4426-b695-528ad7fbe704)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1e73320b-8f94-4ad2-9f59-2eb4a92b9ae4)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/3bb6cf5d-0118-4b47-949f-0dc80b909a0b)

### Relationships
* Introduction to Relationships
* Entities relationship define how records can be related to each other in the database.
* Similar to database relationships but very easy to create.

* Types of entity Relationships

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/b07bc439-6e26-4b23-b739-02b0b45fefd9)

1. 1:N Relationship
* An entity relationship where one entity record for the **primary entity** can be associated to many other **related entity** records because of a lookup field (Foreign Key) on the related entity.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/f6947b00-629a-4926-b909-21cd78fb5de2)

* The classic example is account to contact relationship in common data service.
* So account is the company that we store, the customer company and the contacts are the individuals who are related to that company. So when you create a relationship in common data service, it will create two controls.
* One is the lookup attribute. If you know the database relationships, we have to create a foreign key in order to make this relationship happen. So that lookup attribute is nothing but primary key of account is stored in a contact table as a foreign key.
* So another column gets added in the contact table, in fact, which represents the primary key of the account only. So that's how 1 to N relationship is established.
* And also there is something called sub grid control, which is nothing but the UI control which will allow you to visualize the related records from the account perspective.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1bc57818-95c5-4c47-8c5d-11bb956a3120)

* So we have account table on the left hand side and contact table on the right hand side account table has got the account name, which is kind of generic. You understand it, and the account ID account ID is the primary key here in common data service, all the primary keys are stored in this way.
* You can see the data type here. This is not an integer. This is like a hexadecimal number. So it's a 32 digit hexadecimal number. We call this GUID globally unique identifier. So that's how all the unique identifiers are stored in common data service.
* So the account has got its own account primary keys when you create a new record. So this will be automatically inserted into the table.
* And also we have a contact table, we have first name and we have parent account ID, So this parent account, we call it lookup in common data service.
* A lookup is nothing but a foreign key, which points to the primary key of the account table. 
* For example, in this one, if you say the first record, the John contact is related to Contoso because the foreign key here, this matches with the primary key here. So John is related to Contoso and also we have a mark. Contact is related to Stark Industries because now we have the IDs matching right And also the third one, the Stella is again related to Stark Industries because you can see the parent account ID here, which is matching the Stark Industries primary key. And the Mary is also related to Stark Industries. Okay, So when you create a one to many relationship system will insert a parent account column here so that you will be able to map it to the related record.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/20419598-5fd8-4901-9a77-a10aa3281b0d)

* See here you have contacts sub grid. So sub grid is attached to the primary entity, which is account in this case. So the sub grid looks like this.

* Creating a 1 to N Relationship
* Go to the case study of that two expense table.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/a29515ae-0cdd-4bb1-ba7e-5451ccb89692)
* **Lookup**
* Created Lookup Attribute inside the expense item entity.
* Go to Expense Request - Create new relationship as 1 to many and add expense item table as a lookup.
* So this shows you a lookup attribute is created on expense item and a sub grid control can be added to expense request entity which will allow you to visualize all the related records.


* **Sub Grid**
* Go to expense request forms and from navigation add sub grid - check box tick & select appropriate & save.
* Sub grid Added
* Open expense Item Form - now you can see expense item into that add that column & Save all.
* Open App - Hard Refresh - Add data in expense request - from Sub grid add expense item & save. Check in expense item table whether it got added or not.

* Introduction to Relationship Behaviour
* When an action is performed on the primary (Parent) record, what happens to its related records?
* For example, if you take a, you know, expense request and expense item relationship, so when you delete expense request record, so what should happen to all its related expense item records? Those records should be deleted or you want to retain those records. So these are the configurations that you need to set similarly to delete.
* We also have assign assignments change of owner, right? So when you assign an expense request record to your colleague. So what should happen to all its related expense item records?
*Should those records be assigned to the same owner? Answers like this can be configured using relationship behavior.

* **Types of Behaviors**
1. **Referential Behavior (no cascading at all)** - default option. Referential means there is no cascading. Cascading is nothing. But whether the action is getting cascaded to related records or not. So there is no link between the primary entity to the secondary entity. So whatever you do on the primary entity, that action will not cascade to the related entities, right? So that is the safest option.
2. **Parental behavior (cascading all)** - Parental is you can think like a tightly coupled 1 to N relationship. Every action that you perform on the parent record will cascade down to all the child or related records as well.
3. **Custom Behavior** - that you can customize when you create a 1 to N relationship. Custom means you can choose the custom behavior like, you know, whether you want to cascade all the records or cascade only few records.

* **Custom Behavior**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/01a04a17-01a1-4f04-a2db-e0ccc91c369a)

1. Cascade Active - It is similar to parental because in the parental we have cascading, right? But the action will be performed only on active records. Not on the all the records because there could be inactive records. Also, when you delete an expense request, record only active expense item records will be deleted.
2. Cascade All - Equivalent to your parental relationship.
3. Cascade None - Equivalent to your Referential relationship.
4. Remove Link - it will delete the parent record, plus it will also remove the lookup value in all its related records.
5. Restrict - the restrict will prevent you from deleting the record when there are related records to it.
* In our case, you cannot delete the request entity. You cannot delete the expense request unless you delete all its items first. So in that case you are going to keep restrict 
6. Cascade User Owned - It will only cascade the records that are owned by the current user. If the records are owned by different user, those records will not be cascaded.
*So these are all very advanced options. We rarely use these options.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d088442e-7185-4d38-a586-f2459bb23cef)

* Sharing - Sharing is nothing but transferring your permissions on the record to the other user.
* Reparent - Reparent is when the lookup value is changed in the related entity, then what should happen?

* Relationship Behaviour Case Study Northwind Approach
* Go to Case Study
* we already created a 1 to N relationship.
* Now we configure the behaviors for that relationship.
* So the **requirement **says that the app should not allow you to delete expense requests if there are related expense item records.
* Type - Referential. Delete - Restrict

* Relationship Mapping

* The relationship mapping allows a related entity record to auto populate data from primary record.
* Mapping Fields can be a huge time saver.
* EG - f you are frequently creating new contacts from an account record, we all know that account and contact are related. So from account to contact we have one to many relationship. So within that relationship we can use mapping. So when you are creating contact record from an account, you can auto populate some of the data from account.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/cfa85d3b-9a10-4d80-af89-9c8f8a55a409)

* In above it's not mapped yet so when i click on new expense item, the field will be blank from item - like below.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/08e51e66-a253-40d1-bffd-d5799786e91b)

* **Mapping**
* Switch to classic - EMS - Entities - Expense Request - 1:N Relationships - Search - Primary - Expense Request - Related - Expense Item - New window opened - select mappings - New - Select same name from both side like - Check data type to be same - title - save 
* Go to expense request solution & publish.
* Now check add expense item

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/f29306b9-e13e-4a10-8fca-7986848a2258)

* As shown in above says that when click to new expense item. Title is filled automatic.

* **Rules**
1.  attributes can be mapped between entities that have entity relationship.
2.  mapping can only be done in one to many or many to one relationship. You cannot do mapping in many to many, and attributes can be mapped between entities that have entity relationship.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/dfd1da89-0230-441d-8a45-6ea863e9bc93)

* Introduction to Hierarchy Relationship
* This lecture is part of one to many relationship within 1 to N. There could be self relationship. So self relationship is nothing but primary entity, secondary entity. Both are actually the same entity.
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/677aef3a-afdb-4b17-92dc-93b913879c14)

* For example, account to account relationship. Think about account and Sub account scenario, for example. Alphabet is related to Google, YouTube and other companies.
* So how do you depict this relationship? - By creating one to many within the same entity.
* When you have self relationship, for example, in common data service, there are some self relationships between accounts and there is also self relationship between cases. A case is nothing but a ticket, right, which comes under service module.
* Another example I could say is product. Okay, product to product is also a self relationship. So when there is a self relationship, you can visualize the hierarchy of it.
* For example, you know, you just go to all accounts here. When you open this before the record label, you see these icons here, hierarchy icons. So click on one of the hierarchy here. And it will show you the relationship between the records.

* Many to Many Relationships
* Many to One - Many to one relationship is just 1 to n relationship viewed from other entity.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/7a5aea20-3280-466f-a0c5-d36117dc8c5e)

* **Many to Many**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/56ccebbe-6310-4a7d-b952-792b05fb0ee9)

* A student can attend more than one course, and a single course can be taken by more than one student. So in order to have this, we need to have sub grid controls on both entities. So there is no lookup concept here. So you have to go to student and add the subgrid control and you have to go to the course and add the subgrid control there also.
* So in the UI it won't show you the junction table or intermediate table because that is just that abstraction. What we can see is the ability to create many to many relationship between the entities.

* **Creating a relationship - 1 to N**
* i've 2 tables - Book & Author.
* 1 author can write multiple books but 1 booo can be written by 1 athor only so at that time add loopup.
* Add column in book name author and add lookup field as author and add to forms

### Introduction to Views
* Views define how a list of records for a specific entity is displayed in the application.
* A view contains a grid with records listed under select column headings.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/7cb30e4f-6999-463d-8796-d0d87cd92edf)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/674f9185-0d8f-4de8-8daf-4e7336dba4f0)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/39b588f3-5c4b-4fed-b074-9b06c19ace04)

* So system views are those views that are configured within the solution. And the personal views are those views that are configured by the users so they are not part of the solution.

* For example, an employee can go ahead and can define his or her own filter criteria and define the view, and that is their personal view. System. Views are part of the solution and they are created by the administrators slash customizers.

* **How to create view from existing**
* Go to solution - select table - select app - select table - go to view - Expense request - Drag the column what you wanted.

* **How to create new view**

* New View - create - sort or add filters as needed.

* **Non-public System Views**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/71fb2694-8531-4038-81a7-895582e07d34)

* **Advanced Find**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/eb0fa286-9cdc-485c-af2a-bb139d07a2eb)

* **Lookup View**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e07314fc-1f3f-4487-ac2f-b7925c686569)

* **Associated View*

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/0a05299e-26d5-40f6-ad96-c5ce3721dfac)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/4d481647-afce-4270-a7d2-72eb9630e9b5)


* **Quick Find View**
* For every entity you have to customize quick find view.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/dcd2161c-be0c-449b-bb49-e62a3bcea148)

* So with Quick find active view. You can configure search columns or find columns. Find columns for that entity.

* **Personal View**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/af4c6cc5-0d3e-4503-acf8-35fbef75b4dc)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e9bcd686-cc86-4dfb-90ef-d3670d85a2c2)

### Advanced Field Types

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/5f469147-56bd-4c96-946c-b4537c1d59db)

* **Calculated Fields**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/46ce7e87-4851-46ef-94c8-1ed89fafac01)
* While creating a column, there would be a option of calculated, select & set condition as you wanted.

* **Formula Columns*

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/3f632637-72aa-422a-ad2f-6bd5e2acef82)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/44d1c782-d4f6-4bc4-84fa-6b459fe43422)

* Add new column - data type formula - Add formula as you wanted

* **Rollup Fields**
* These role of fields are used within one to many relationship.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1ededa25-fb98-43e2-b354-7cba37e933dc)

* Add new column as total amt in expense request table - datatype currency - select rollup and add into that expense item as a related entity.
* Aggregation is sum of all expense item.
* add that column into forms & Publish.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/0cc10cb8-0278-4791-b0c7-370a50fd3daa)

* Check on app is the total amount showing or not as expense item is added. If not then there is a small icon before total amount - click that and recalculate. If this button is not working, the reason could be there should be currency lookup on the form so that you know you can select the currency here.
* To change currency - in app - go to settings - personalise and change.
* settings - advanced - system jobs - view - recurring system jobs - Calculate rollup fields for the aa_expenserequest entity - open this - actions - Modify Recurrence - this will - Modify the schedule for selected rollup calculation jobs.
* its shown one hour so it'll automatics update every one hour.

### Form Types

* An entity can have more than one form.
* By default, a custom entity comes with one main form.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1dfc5281-b9bc-439b-80dc-0e511e588274)

* **Main Form**
* These forms provide the main user interface for interacting with entity data.
* As said, entity can have more than one main form. 
* Now the question is in which scenario you are going to create more than one form per each entity?
* -- I can think of an example here. There are two departments and depending upon the department, you would like to show them different set of attributes or different form layouts. So this is possible by creating more than one form and restricting users only to display the selected form based on the security permissions. So that is completely possible.
* And I can think of another scenario with respect to our project. For example, if you go to the case study now, every user can easily edit a status reason here, even employee can approve the record. Let us assume that the employee should not access few attributes, including status reason. Or maybe assume that there are other attributes also. So in that case I create two forms one for manager, the other one for employee.

* We have one main form  - label that as manager - click save as copy and create new main form - 

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/810b736a-1953-42ef-9ecb-0450cb211a31)

* For security roles, need to switch to classic - 

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/9e50ba3c-2b78-4d48-8056-52e306131ab7)

* got to table - forms - enable security roles.

* **Quick Create Form**
* Basic Form optimised for creating records quickly.
* Quick create forms are optimized for creating new records so that you can work on them very quickly.
* Imagine you are creating a new record. Most of the times we don't fill all the attributes. We only fill mandatory fields or probably some more fields extra. So most of the times 90% of the fields we don't feel at all. So what we can do is we can create a quick view form with the minimalistic layout and we'll keep it at the application level on the top here so that you can quickly create those records.
* Plus button on right corner -  where we can add for quick create.
* to create new quick create, add new form but it would be disable -  to enable it - go to properties of that table - advanced options - check create quick box save .
* Now you can create a form and add only required columns.Save & Publish.
* Need to add table in app - go to that table form - right side add form.

* **Quick View Form**
* To display additional data for a record that is referenced by a lookup field in the form.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/258bc5cb-d028-448c-843f-a69eb9f2f031)

* If you carefully see created by, it only shows up the user's name. Right? Because that is the primary attribute of the other record. So if you want to find out other information, for example, how do you know users email? How do you know users manager or how do you know users? Login ID Right. So all these details are available only within the record, right? By default lookup only shows you the primary attribute. So by using quick view form we can display more attributes of this user entity.
* Add existing table user. Create quick view form in user. Drag drop the details you want like email or manager. Label name quick view.
* Need to add that in expense request - open form of employee - add component - quick view and select the name which given in label for quick view.

* An IFRAME cannot be added to a quick form.

### Introduction to Business Rules

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/a8ce7589-48bc-46dc-b432-06e5d0bd3a47)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/90ad3618-f2e9-4b48-9dd1-9d3f55bd4900)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1a6d011b-b1a4-4384-9e18-40905ee09a40)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/6c98dd76-3354-4476-8e88-a7942ed27df2)

* Go to solution - contact - business rules - Add new  - new window as below.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/48d0e168-dd40-4070-8808-910cf2c8b7a2)

* So there is a box down below and that says that if and then condition. So this is just like an algorithm. So you just need to define the conditions and actions on the top and it will display the algorithm or a program here down below.
* every business rule starts with a condition.
* If a contact's marital status is single, then disable the an attribute called anniversary.
* Click on condition - update properties - field = marital status - Value = single -apply.

* Condition True/False actions to be taken.
* Drag Lock Unlock at true side as below

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/0e8378e1-cfb9-49b0-9a75-273b4b46ecbc)

* Lock anniversary field from properties as condition say that if marital status single =  yes then anniversary column should get disable.
* Drag Lock Unlock at False side as below

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/8bcdd9f6-23c2-4f98-9af4-765232835f6b)
* Unlock Anniversary field.
* Change name of business rule - save & validate to check errors. & then Activate
* When i select married it gets enable and i add some anniversary date - and sudden i change to single then it gets disable but that date still shows.
* For that add one more action before locking - set field value - anniversary - clear.

* Scope of Business Rules

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/604eebb1-0157-44e6-b408-02f8884b52a2)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/5b78876d-9fa8-45b2-aece-4a3b753ae792)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/f51a59e3-5c7d-4853-83ee-559b189e586e)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/bbcea63a-240d-4f6d-aae0-6cf776c47b2a)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/dbe9f5b7-255b-4a2d-a429-6691d5014635)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/5278dab4-41f1-4983-af12-d5a6d7d1b8b3)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/f3abb795-a659-483f-bdda-051ef5f725da)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d81710de-4924-4d0e-bfd2-269781a47fbc)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/2beff601-191b-49ee-8302-a4999b250816)

### Security
* **Security Model**
* CDS is designed by keeping such concerns in mind, especially the data security.

* **Main features of security model**
1. Users can access only that data, which is appropriate for their job role. = They should not access anything more than what is required. Anything less than what is required to configure it. We have so many features inside common data service.
2. Different roles introduced and data access is given based on these roles. = So you can create any number of these security roles and you can restrict access to the data. Here, data means the entities, right? So you can restrict access to the entities based on those roles. For example, you can design security in such a way that only managers can delete account record. Any user role can create the record, but only manager can delete the record. So these kind of rules are possible with the security role concept.
3. Users can share data with others without giving ownership. = also we have something called sharing access. Even users can share their data with their colleagues without giving the ownership of the records.
4. User management is done at Office 365 (Microsoft 365) level with help of Azure Active Directory. = So user management is done at Office 365 level. And in the background you have the support of Azure Active Directory. Active Directory is the place where authentication happens. For example, if you log into CRM directly, those credentials will be verified in the Azure Active Directory. So you can add the users and remove the users and you can do like, you know, forget password. All such stuff can be done at Office 365 slash Microsoft 365 software and in the background it uses Azure Active Directory since our application is cloud based application. So all the authentication happens via this way.

* **Adding a User**
* https://admin.microsoft.com/

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/44294a66-e342-47eb-904b-ece95cabdb8f)

* Here you see all Microsoft SaaS products. SaaS means software as a service products, all these applications.

* **Users and Ownership**

* **Business Units**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d704d409-7feb-46fa-8c14-964159f2c373)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e647ad40-4911-48dc-8942-a1fadeb4ef1c)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/6286d054-1cba-4b26-a4d9-db906ffd297d)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d315c5de-7eea-4e77-8545-90f18584dce6)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/3115e452-af90-43b9-9c1d-8edb3e9d05de)

* For Business Unit - Go to app - settings - Advanced - 

* For Business Unit - Go to Admin Power - https://admin.powerplatform.com/ - select environment - settings - users & Permissions - Business uniit - create new one as u wanted - US - CA.
* Go back and select user.You've create  2 users - Select any one and left down side - you can change business unit. 

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/ebcb899f-88f0-4295-b451-81018e0f5954)

* So it is always through the user because users can own the records. So when the users create record, they are the owner of the record, or someone else can assign the records to the user. Then the user becomes the owner of the record.

* **Introduction to Security Roles**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d639c5c0-b7bf-4d27-8c03-1152bdcc963e)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/80b1cf25-cd36-4f4d-9c1c-43de0412ce5b)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/40a15d94-4d7d-4b1d-b675-68a336b0b278)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/c255ea51-743f-4fa8-a96d-8ffd9b064994)

* And there are task based privileges, for example, whether you can print the code or whether you can email the customer or whether you can assign a security role.

* For security roles - go to app - settings - advanced - security from top - or you can go to admin power platform - settings - security roles
* For example, I want to create a new security role called sales Manager. So look for a role that is closer to sales manager here and you can copy that one. This is a good idea to copy the existing role before you customize because you are not disturbing the original rules of the product. So if something goes wrong so you still have something to refer to, right? So I'm going to copy this sales manager. And it is asking the new name. 

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/35f183e5-be47-44e6-bae5-c83efbf5e2c6)

* And if you scroll down and you see something called miscellaneous privileges, these are the task based privileges.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/2495ac9e-987b-40c1-a556-2ab2a9df4240)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/5811ae1e-a50a-4f2a-9afd-4d2c4afd4e47)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/bf133cb1-d64b-4ae2-a925-ecc2fb4d746b)

* we have something called access levels down below. You see there are different access levels like non-selected, user level access, business unit level access, parent child business unit level access and organization access. So it is not simply yes or no here.

* **Deep Dive into Security Roles**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/aafd6dff-afe3-48cc-81d1-5cb48bbcccd9)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/c5e89679-d063-47b3-95c2-cd1eba7ddbe7)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/26466b5c-f572-4a9c-ac2e-4f01bfd925de)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1d84f690-7b63-46ec-ac5e-c68f5ec1193d)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/dd0844aa-2de1-420a-847c-b3683b83238a)

* **Demo on Security in Dynamics 365**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/82d126fc-2c62-4782-b00a-a74a8f615f31)

* **Sharing feature in Dynamics 365**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/27cd1df2-5567-4a10-a506-9294b63983b7)

* So if anybody is going on vacation, you can tag another user. So you can provide all the security that you have on that particular record to the other users so that other user will work on that record. Once you come back from vacation, you can unshare the records so that the target user will not have any privileges on those records. And the advantage of this sharing is it is very dynamic, which means that any end user can decide whether the record has to be shared or not. So it is not system administrator, it is the job of end user and they decide if they have to share or not.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/63879e63-41f9-48fa-8036-1480754e70cc)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/a9d50d49-6506-4272-a948-f99065352336)

* Like i've accounts entity and i've few records in accounts & wanted to share 1 particular account so i'll select contoso = name of account - dot right click and share.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/37fc851d-6b79-4ab3-94bd-04b4923014db)

* **Owner Teams**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/bd47fd76-1d5f-4485-93e9-a06d2ea3cd8c)

* A team is nothing but a collection of users. Either they can be from one business unit or they can be from different business units. And so there are different types of teams we'll discuss in a moment.

* So so far we have just seen users owning the records, which means that there is an owner lookup on most of the records and you can see users there, but you can also assign the records to teams as well.
 
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/8b8de49c-ad32-479a-83b4-50080ba33d68)

*  by default when a team is there most of the people assume it's a owner team only.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/12e9a047-e9e7-4c7a-a4f2-1d3d24cb44b9)

* why having a team is important? = Because creating a team helps our easy sharing and also easy applying of security roles to a group of people. Because instead of assigning security role, let's say to ten users, what you can do is you can group all those ten users together and you can assign a role to that particular team instead of each individual. It is efficient to use teams and also sometimes it is very convenient and there are some other facts that you have to know.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/131c71ad-d47f-4cdb-bff5-eeb14d017efe)

* Go to same settings & go to teams. (Settings can get accessed from 2 sides - 1. App & Admin power platform.)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/ddb2e246-c4fd-4394-a37c-2d1323890343)

* Difference between Owner & Access teams

* **Access Teams**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/87b73715-da49-4291-b47f-705eb3fa5d97)

* So for example, if anybody else opens this record, so they don't know that this record is shared with some other person. So that is another problem. Unless you have to again go back and again open it share and then you see that this record has been shared with some user, so which is not good. So that is the reason we have access teams.


![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/a1edb2c1-a02c-4366-bf48-8131d847914f)

* Go to any table like account - settings - more settings - collabaration - check auto create access teams.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/45f40083-2bdd-4d4c-afe7-024753ba5142)

* Go back to security - access teams - create new - entity -  account - 

* Append and Append To also which are useful when you are changing the lookups
* Create 2 access teams - 1. read only 2. all except delete.
* Go to accounts forms - main - add new component of 2 tab - add subgrid - dont check auto - select users - default view - associated record team members. So this is very specialized view designed for access teams only.
* Double click on grid - team template

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/718796ce-91d6-45ff-9eb8-6c4c0577e134)

* When we create a team & when we share something to team but wanted some person to get all access and to some only few that time we can use this.

* **Field Security**
* Applies at the field level. So far we discussed about security roles. For example, when you give read access in the security role, you are giving read access in all the attributes of the entity. So if you want to restrict some attributes because the data could be more sensitive, such as credit card information or personal information like Social Security number, what you can do is you can provide read access to the entity and you can restrict the access to specific fields based on field level security.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/ce813596-af54-4a0a-a670-f1f2d8cf2937)

* There is something called **field security profile** that you need to create.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/0fdcdf73-5e47-4be8-9000-0c2104685eef)

* So the system administrator always gets the access, regardless of field security is enabled or not. But if you want to control access to some group of people, you need to add those group of people into a record called Field Security Profile.

* Log in as administrator - go to table - account - column like annual revenue open - more options - check enable field security
* in column - new - other - field security profile - give name & save - add team or user to it and down side there's a field permission to give which is another way to give field security - first was to check enable field security.

* **Introduction to Hierarchy Security- Manager**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/7599f7c1-2175-45ca-ad41-bf1690b1711c)

* But it is very easy to understand and this can be used in conjunction with all other existing security models such as the security roles and sharing.
* But as I said, this is very advanced and we can use it only in few cases where you have complex security requirements and it also offers you the granular access to the records and it helps to bring maintenance costs down because the security works dynamically.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/9b2b04ab-48af-4765-98de-61faba5ebf37)

* Manager Hierarchy is an hierarchy. I think you know what I'm talking about. If you open any user record, you see manager lookup there. So we have a self relationship between user to user entity. So it's like one user reporting to the other user. So we have a lookup called manager. So the manager hierarchy leverages that hierarchy.

* **Manager Hierarchy**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/7f72fe71-1139-4ebf-9ec0-dfab87f55d13)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d4a99e1f-6300-4031-9185-2b82994fb743)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/9ccd00fc-2f18-422b-b7c8-64a0b9e937f1)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/bb496c9c-26cb-48f6-baf4-19bba7bd03b5)

* So this is very important, guys. So what is the meaning of that? = The manager will automatically get the privileges of all subordinate records.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/a42cfa1c-a41b-407e-9e6b-373b2dfb2c0a)

* Only both VP are immediate subordinates others are non-immediate subordinates for CEO.
* go to settings - same as always - go to hierarchical - check enable & save.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/a6380be0-ff73-4ce4-9cf8-9ae98992e5d0)


* In above, rick smith is reporting to satish reddy. When manager hierarchy is enabled, it will consider this attribute.
* This attribute is very important.

Now here, let us assume that i don't have admin privilege. (I means Satish) I'm just normal manager. Now whatever records owned by Rick Smith, whether they are like accounts, contacts, any entities, including custom entities, i also have access to all Rick Smith records because Rick Smith is just reporting to me and I'm entitled to access Rick Smith record. Let us say that some other person is reporting to Rick Smith, then I can only have read only access on Rick Smith's subordinates.

* So immediate all the privileges except delete non-immediate only read access.

* **Hierarchy Security- Position**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/95902701-780f-4cea-a8db-cb6918e99f00)

* So positions are similar to groups. Position is nothing but group of people. For example, in the first position you can have managers as one position and associates as another position. And here associates are reporting to managers. And also in a similar way, managers can report to senior executives. Here we create positions and we assign users to those positions.

* go to secutity - check position from hierarchical - configure - add new directors, 2. managers & parent is director, 3. Assocates & parent is Mangers.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d45fff13-bc11-4165-9e22-70e6f7623603)
* Go to any position and add users as director or manager and so on.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/ad5a7567-326a-4e26-acfe-769a010b2952)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/5108b424-a5f2-49ea-90ba-825231850dab)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/83a41bf2-9c47-44c0-a08c-72fdc81c8928)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/06b1c0d7-ab55-40cd-9e8a-235b3f5d2ec5)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/c7c4639c-807c-4fed-bfc2-dedee2dca4b6)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/bc698b59-7c36-4f10-8d8f-4531d18b7e9f)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/094ae926-4f8c-4ae3-9c29-3388767261b6)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/0c884cb1-f209-4fe1-90db-c5f047e2fb2d)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/853af110-be85-43e4-a89f-69f6c5350dc7)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/3f6b48ff-7ef7-43ec-96ac-a3a31b121cd0)

### Power BI

* Power BI is a business analytics service from microsoft.
* Power BI provides rich interactive dashboards, reports, etc.

* Go to admin.microsoft.com - left side under billing - purchase services - bottom side = Power BI

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/2156bef4-0daa-472d-a9ef-03982e83f706)

* Power BI Pro - Details - free Trial- Try Now - wait a min or 2.
* So we got the power by trial, and now we need to enable power by for the admin user.
* So go to admin center again and users go to active users.
* And make sure the admin(Main User) open that user and go to licenses and apps.
* So Power bi Pro is not checked, so check this. And save changes.
* Go to Power BI

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/73c0d4ae-9ad0-4cc5-ad7c-9618388b1346)

*  we download another software called Power BI Desktop so that we can edit the reports and dashboards.
* To download that, you go to Google and type Power BI desktop. You can see there is a download free. You can click on this. And it will open a Microsoft store on your Windows machine. So click on Microsoft Store. Launch
* Power BI Desktop is a software where you can build the reports and all. And the first thing is to build the reports. You need data, right? So you can get data from different sources when you click on this data.
* Power BI App from microsoft - get data - dynamics 365 Online click - So this is the starting point where we connect to Dynamics 365 Web service.
* So here there is something called Web API URL. So Dynamics 365 has got API. In fact, the two types of APIs. One is Soap API and the other one is Rest API or Web API. So it is asking the Web API URL.
* So all we have to do is we have to copy paste the web API URL here and then it will connect to our common data service. So where do you get this web API URL?
* You can get it from the UI itself, so you can go to our application. So you open the expense app & Advanced settings - Customisations - developer resources -  there is something called a web API URL. So copy this web API URL and you can paste here & connect.
* Asking for authentication - Organizational Account - connect
* It'll show all entity so select accounts.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/362f5a4d-b157-4ec7-a445-492c73c5e041)

* Select map from visulization.  just added this and now I want account locations on the map.
* So for that I have account entity here and account entity attributes. So I have address attributes and in common data service we also have something called latitude and longitude. Those attributes are already there in the database, but they are not visible on the UI. But anyway, you can still use those, you know, attributes. You have to drag and drop those attributes into these.

* These are the fields that are required by the map. For example, it is asking location, legend, latitude, longitude, size tooltips, right? So these are all the options that we have to fill from these attributes. All you have to do is drag and drop the appropriate attributes into these panel. First, let me search address one latitude. Right. So I'll search this here. Address one latitude. Yes. So drag and drop into the. Latitude. And in a similar way, you can do that longitude as well.

* Legend is nothing but the name of that. Right. So what do you want to show there? I want to show account name.
* Save & Publish

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/09b4dcc8-c313-4dab-bd07-31f72a2f757d)

* So once it is published, you can click on this link and which will open up online Power BI and here you'll be able to manage a few options. You can go to workspaces.
* Yeah, you can see under datasets there is a map and under the reports there is something called map.
* We successfully created a report. So there is another step that you have to do. There is something called pin, a live page.
* So click on this and you have to add this to a dashboard, otherwise it will not work. So now I'm adding report to a dashboard. Give name to dashboard - pin Live.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/02baa1a4-b4f1-4708-b2ae-b8735e6130b8)

* If this occurs - Go to file ----> Option and settings ----> Options ----> Global(Security)- Enable Map and filled map visuals.

* **Creating a Power BI Dashboard**
* Now we'll see how to integrate Power BI report inside the Dynamics 365/ Power apps.
* go to settings from app - advanced - administration - system settings - reporting - Set whether users can embed Power BI visuals - YES
* That's it. Now, you will be able to embed those Power BI visualizations inside Dynamics 365.
* Click on expense app - Sales Hub - go to dashboard - new - Power BI dashboard

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/5af9883b-0391-4af9-b584-ebf38a8ad3b4)

### Reporting
* Tag & Doughnut are not supported.
* **Create & Configure Charts**
* These charts can be created within the application. So before creating the charts, I would like to mention few important points here so we can either build these charts and dashboards either in Dynamics 365 or we can also use power. BI Power BI is another Microsoft product which is very famous for designing the reports, and you can leverage that and you can use Dynamics 365, or you can use a common data service data to build reports in Power BI and later you can integrate Power BI reports with our application.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/26cd568b-e16a-4e58-8afd-44c6569854f3)

* Data means it's entity data like contacts, accounts, reimbursement requests.
*  these charts are integrated with view because earlier we discussed about views and I said a view is nothing but a query to the database, right?
* So you're going to use those views which are nothing but queries and you're going to build charts on top of those views.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/dba41baf-9e2c-4368-9ea2-f87d9de4212a)

* Either a system administrator can create the charts in the sense that, you know, you can build as part of the solution or even an individual user can also create the chart depending upon the privileges the user has got.
* This is similar to your views. For example, we have personal views and we have system views, right? In a similar way, we have system charts which are created within the solution and also personal charts which are created by business user.
* And those personal charts are only personal to the user, whereas system charts are available across the application and system charts can only be created by either administrator or system customizer role.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d0bf9ca7-1126-4e41-8f85-0174dbdc34bd)

* **Create Chart**

* Open Solution - expense request table - charts - new - Select the view - (|=Y axis, _ X axis) - legend entrires = Y axis & Horizantal = X axis
* Save & Close. Publish. Check in app.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/6f5ce85f-77b1-40f5-8cb2-215a23c65caa)

* So this is like looking at the chart. Without dashboard, we have something called dashboards. We have again, different types of dashboards. So we can also, you know, keep these charts on the dashboard and we can give access to the users, to the dashboard. In fact, that is the most popular way of doing it.

* **Classic Dashboards**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e29c84ac-7a8c-4f55-87c2-dce18cdd308c)

* **Dashboards in CDs**
1. Global Dashboards (At the solution level) (Aka Classic Dashboards) = So if you created the solution level, you can add charts from any entity into that. So it can hold charts from different entities.
2. Entity Dashboards (Interactive Dashboards) = Are specific to particular entities. which are at the entity level. For example, these dashboards can only show you the charts related to those entities only.

1. * Global Dashboards = go to solution -  select expense app - add new dashboard - 2 column - Insert chart as required.
* Increase - decrease height width from top right 3 dots.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/bc522c28-2b5f-42c1-8816-2668a24053c4)
 
* iFrame is nothing but external web page you can show here.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/6739b1fb-a2b8-4d65-acba-0b548a5b3ba5)

* Web resource is a custom HTML page that you can host Inside Dynamics 365.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/5fab75ef-e03b-44b2-9e45-7518afae8cd7)

* So this is the relationship assistant. There is a control called relationship assistant.

* The next question is how do you insert into your app? = Go to power apps - app - expense app - edit - switch to classic - click on dashboard - uncheck all & select only expense which we want & save.
* And the next thing is we need to display this dashboard inside our sitemap. Go to sitemap - add subarea and add dashboard - Default Dashboard - Expense which i just created. Publish save  -  Publish all customizations.

* **Interactive Dashboards**

* 2 Types
1. Single Stream
2. Multi Stream
* Stream is nothing but a view. You know what is a view in common data service, which is nothing but a query to the database.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/69b8345a-00d5-49a7-bc48-54bc0bc0952e)

* Multi stream is because down below here you see there are four streams. One is called active cases, my resolved cases, my draft emails and my activities. So each stream is kind of a view. And why are these called streams?

* Because like views, these streams are constantly updated. So this is like a live data and on the top you see something called filters.
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/b5bc02a0-28f7-4c3a-818e-bff963822bb6)
* These are called visual filters and these are typically charts that we can create and insert on the top.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/06d17510-66fa-4138-83f8-a338b21b57cf)

* So on the top you see the filters, the chart filters on the bottom, you see the streams. So this is one type of dashboard called a standard dashboard.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/2d9bcf3e-5905-4ed4-916b-fc60a965fa09)

* And there is another type called tile Dashboard. Also in the tile dashboard you see the tiles instead of streams. So that is the difference between standard one and the tiles one.
* So here a tile is nothing, but it's like a count of records, which shows some label and it will show you count of records in that view. And in case of standard, as you see, you don't see any tiles here. You only see streams down below.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e14fac8e-7735-4ea0-ad34-10548512c8b4)

* Apart from this, there is something called single stream dashboard. In the single stream dashboard, you can easily observe single stream because on the left hand sidethere is only one stream and you cannot add more than one stream.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/973db93a-3472-47bf-a891-41bef8756a13)

* Here and here the stream is active cases. Cases are nothing but like a tickets in the customer service module. And on the right hand side you see a collection of charts and tiles also. So this is about single stream dashboards.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/8a9129ca-05c7-483d-9993-94fdfc6a7d32)

* If you select 2 tab - it'll open 2 tab

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e33ef8cf-7c00-4b75-8172-ab2fa0b38c67)

* If from this 2 tab then 4 tab will made. Save publish
* Play app - go to accounts in app - Top right 3 dots - open dashboards


* **Creating an Interactive Dashboards**
Go to solutions -  app -  account - inside dashboards

### Introduction to Processes (As Course Video)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/c916e2c7-71af-400b-8833-8e3c42a788b8)

* So here workflows is the most important thing. And apart from these three, we also have something called power automate, which is another product of Microsoft.
* So we have a very good integration with power automate so we can leverage all the power, automate flows to automate the business logic here or to define the business processes.

* **Workflows**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1a774c1b-faaa-4f93-9b27-a4fd0cf786aa)

* A workflow is kind of a background process which does not have any user interface. Usually it is triggered on some event on the record.
* For example, on create of record, on update of any field or on delete of the record, right? So these are all the events. Typically the workflows contain an event, and after the event it will trigger some series of steps and rules.
* So this is what workflow does, and we use workflows to automate the business processes instead of doing manually. We just automate it in the background.
* Used when automation doesn't require any user interaction. = Workflows doesn't need any user interaction
* Each workflow process is associated with a single entity. So this is called the trigger entity.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/9f68653f-17c5-4928-8a38-99e7d8f0ac57)

* For example, let's say you want to send out an email to the customer when a contact is created in the system. Here, the trigger entity is contact. So you have to register a workflow on the contact and you have to send out an email.
* So workflows can be initiated in two ways. One is **manually**, the other one is **automatically**.
* So the manual initiation is when you decide to run the workflow, you can decide and automatically means based on the events, as I said earlier. 

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/92e11879-d37f-4bdd-a6c1-c77549f97195)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/a6fb0832-7ff6-4a34-a209-cde7682baf57)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/01d5c894-922d-4e79-bbbd-8a9ffc899890)

* And when you are designing any workflow. So you have to consider few things, such as when do you want to start them, you want to trigger it manually or you want to trigger it based on some event like let's say on create of record, on update of record, on delete of record. There are also other advanced events and also you can run the workflow either in real time or in background.

*  **Creation of Process from new UI**

* With the latest update of Microsoft, users now have the capability to create workflows directly from the new user interface.

1. Click on the "New" button at the top of the interface.

2. Choose the option labelled "Automation" from the dropdown.

3. Within the Automation section, choose the "Process" option.

4. After selecting "Process," you see three options i.e. Action, Business process flow, Workflow.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/67c6200a-4405-4c74-96e8-471990a9163b)

* **Action**: These are like special instructions or tasks you can create in Power Apps. Instead of following the usual steps of creating, updating, or deleting data separately, you can create a single, custom action. For example, instead of saying "create a record, then update it, and then assign it," you can create a custom action like "Escalate". The flexibility of custom actions allows easy modifications to the process without altering the underlying code.

* **Business Process Flow**: Business process flows are like a roadmap for getting things done in a structured way. They help you break down work into stages and steps. Each stage is like a big task, and inside it, there are steps or things you need to do. It's like a simple guide to follow, making sure you don't miss anything.



* **Workflow**: Workflows are a way to automate business processes without needing direct user involvement. They're like behind-the-scenes helpers that perform tasks automatically. When you're designing workflows, you can organize the logic into stages and steps.
Stages make the workflow logic easier to understand and explain, providing a structured view of the process.
Steps are the individual units of business logic within a workflow. Each step represents a specific action or task that the workflow needs to perform.


* **Steps to Create Workflow**

1. Click on the "Workflow" option.
2. Give your workflow a name.
3. choose the specific table or entity for which you want to create the workflow.
4. Enable Run workflow in the background.
5. Choose the "Blank" to start creating your workflow from scratch.
6. Click the "Create" button to initiate the creation of your workflow.
7. You'll be navigated to the old UI, From here, please follow the instructions provided in the video.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/325e9f17-89b3-4f5f-b494-6b1c992ada97)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/c53b308a-29f6-44e6-aac2-f96cbc691622)

* The classic workflows are only available to create from classic UI. So in the new UI, you don't see that here.
* here are four categories of processes basically, but we only discussed that there are only three like actions, business process flow and workflows. We didn't discuss dialogues because these are getting deprecated, so there is no point of learning these dialogues.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d14d08d2-6349-43db-87bf-c68b191ca98b)

* And this checkbox is also very important, guys. So the workflow runs in two modes. 

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/20bd170d-525a-4e67-98d4-30b417496e12)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/11337630-10d6-4de1-9913-02808c3c5be0)

* So this opens up a workflow designer where you can choose the trigger option. So when you have to trigger the workflow. And the second one is what the workflow has to do. So you have to take all these decisions here. The first one is when do you want to run it? So we already decided that it has to run on the account, but when? So that you can choose in these events.

* So these events, for example, when a record here is since you selected account. So record is account here. So when account is created, when account status change, what is status change like active to inactive. So that is the status change. And there is also assigned assigned means change of owner. Let's say when you assign account to another person, then if you want to trigger the workflow, then you have to check this box and also record field change. Field change means you can select any field here. Let's say you want to trigger only on address change. Or maybe let's say you want to trigger only when the description changes, right? So all these attributes you can manually select it anyway. Finally we have delete event.

* I'll just keep record is created. So I want to run this workflow when account is created and also the scope. **Scope **is also very important. Scope is related to security. If you recall this, we have four levels of security, user level, business unit level, parent child business unit level and organization level.

* So when you choose user level. So which means that given the privileges, any user can create the workflows, guys. So it need not be the administrator who has to create the workflows. For example, if a business person is given the privileges to create workflows, even any business person can create the workflows. So in that case, when you choose user here, the workflow will get executed only for the owner of the workflow.
* Where is the owner of the workflow that's here under the administration Tab.
* If you are creating the workflow, you are the owner of the workflow. Since I'm the owner here and this workflow triggers only for me because scope is user level,
* let's say if I want to trigger it to my colleagues as well, or only my business unit, let's say. So then you are going to choose business unit or for everyone in the organization. Then you have to choose organization.
* Remember, guys, mostly, you know, we have to keep the scope as organization because typically the workflow creation is part of a solution management and it is derived by the business requirements. So only admins or developers have to create the workflows. Usually business users don't create any workflows and we give that privilege only to the administrators or developers, right? Which is part of the solution. So always keep it organization unless you want to run it only for one user.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/975b0039-c5c2-42b1-902f-0b67b3c33892)

* And if you scroll down here, you see a few more options. So this is called workflow designer guys, so you can design a workflow in the UI itself. So if you click on Add step, we have some steps that you can trigger.
* So these are like a simple logic statements very much similar to how you write a program. In the same way we have a logic statements like if condition else condition create record, update, record, delete record or status change, assign it.
* So all these actions are there here and after the stop workflow, these are all the advanced things where you can write code and you can embed your custom logic here. But for up to stop workflow right from stage. So these are all the part of the default product. Every dynamics 365 or every common data service instance is going to have all these steps. And after these steps are related to your dynamics, 365 modules. So we are not discussing about these things.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d7861cb7-dfb7-46c1-b16e-55464063d5f0)

* So I just have a scenario here. When an account is created, create a task for the owner of the record. So whoever creates the account, the task has to be created for that guy. And the task is kind of a reminder for him or her to begin the verification of that account.

* Let's say they may manually verify whether the account is valid or not. So that offline process we have to automate. So here a task is another entity inside common data service. A task is similar to a task in your outlook or even on your phone. Also, you have tasks on the calendar, right? So which is similar to that, it's kind of a reminder. To user is going to create the account, then we have to automate this process. So here the trigger is account create. And the logic that we have to write is creating a task.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/60c09889-f0a0-4fb7-9f92-894491734574)

* Account create is already set up here because I have selected account as an entity and starts when when record is created. Scroll down here. You can create a task. Task is kind of another entity. So you can just click on create record and what type of record?
* Select task from drop down & Set properties - set according to your requirements like due date and all - Write subject & description.
* Due date - coz there is business requirement regarding that after 3 days is a due date so set using form assistant - add - okay - save & close.
* Save & activate - Publish & play app - add 1 record in account - check if there's anythng on timeline if not kepep refreshing it. then it will show your task.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/4dbaeab5-4a18-440f-a5cb-e2736ee9c3dc)

* Open that record & check & mark complete

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/bccd335b-a526-4625-bdd8-373d0e7877cc)

* And remember, there is a little bit delay here because of background process, because that is extremely important when you are designing your workflows.

* **Deep Dive into Workflows**
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/865069e3-e901-4e61-a7df-74e18e45ddbb)

* We can change from background to Real time & Activate and try adding record in account.
* And save this and observe this change here inside the timeline. You should see task immediately. So it is loading. Now you see the task, right? So when it is real time, the system makes sure the workflow is completely executed before the control comes back to you. 
* So in the previous scenario, when we had a workflow as a background workflow, so that was kind of an asynchronous workflow and that time you had to wait for some time. And because the workflow is initiated, but the main process will not wait for it to complete. 
* So your form will be quickly reloaded. So that is the reason you don't see any task here, because the task execution takes its own time and it is completed in the background. So this is the difference between background workflow and real time workflow. 
* Guys always remember one thing background workflow is taken care by a different process, so that is the reason it is late. So you have to keep refreshing to see the results. So whereas the real time workflow, all the workflow actions are executed within the event itself, so that when account is reloaded you see the result of the workflow also.


* And there are other options here. One is on demand process. So what exactly is on demand? On demand is nothing. But earlier we discussed that workflow can be executed on this event or you can trigger it manually also. So that is called on demand.
* And remember, this is again a background workflow. How do you trigger this? So that is very easy, guys.
* All you have to do is open one of the record like account and go to flow where 3 dots right top (...)) within the flow. Here you see under run workflow. So this is the classic workflow(Test) that we created and these are create flow and see your flows. This is the Microsoft Flow or Microsoft Power automate.

![Screenshot (1)](https://github.com/DhrupalCS/D365-CRM/assets/138115821/079ab13c-a2f6-48a0-b729-3b244da55008)

* So don't worry about these options. For now. Come back to this one so you can trigger this manually. So this is how you can trigger it manually. Click on okay, now the workflow will run and it will create the task. So can you see the activity immediately? It will take some time. So right now, it is not created because the process is just triggered and it is not completed yet. So you have to wait for some time and click on refresh timeline. Now it got created, so you see another one. Now we created manually and it is not triggered based on the event.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/6c08054b-77d4-4cd0-81dd-99632bd95b7e) 

* So the first one got triggered based on the event when account is created, whereas the latest task is created manually and it is decided by the user when he or she wants to run the workflow. So that is the reason it is called on demand workflow.
* And also another thing is you can also see the workflow logs.

* Let's say if something goes bad with the workflow, if you want to troubleshoot the workflow, you can do that from settings. So you go to Gear Icon here, click on Advanced Settings and there is something called system jobs. I guess we already discussed about system jobs. And there you also find all the logs of workflows as well. So go to system jobs here. And you can see there is one account workflow run here and there is another account workflow run. So when you open this, you can see the errors, but here there is no error because it ran successfully. So you can also see the timestamp of it when it has run. So this is also very important to know because when you are troubleshooting, this is extremely useful.


* **Email Notifications (Workflow)**
* **1. Requirements** = Email to managers & employees based on status change. if the expense request is approved or rejected, then we have to send an email to the employee saying that your expense request is approved or rejected.
* **2. Requirements** = At the time of creating the expense request, we can send an email to the manager saying that there is a pending expense request that you have to go and approve. That is kind of a notification.
* So first I will make a simple workflow here, a notification email to the manager that the employee has created expense request and which is pending for approval so that I will do it.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/1c9023eb-9f06-4618-b767-06d03869fbde)

* Create a workflow & switch to classic.
* Name -  Email notification to manager When expense request is created.
* Be descriptive here, guys, because your other developers or your colleagues can easily understand what this is.
* Category - Workflow.
* trigger entity = when you are going to trigger. Name of table or entity =  Expense request
* So the entity is expense request and the event is create event
* Check box run in background - And you can run this in the background because I think we are okay with a little bit delay there, which is an email anyway.
* Now it will open workflow designer.
* always keep the scope to the organization and starts when when record is created which is already selected.
* Add a step.  Send email - there are two options here. One is you can use email templates which you can create before composing the emails, But for now I'll just create new message, click on set properties.
* So the from address should always be some common address guys such as info at the rate your company `name.com or no reply at the rate some company name.com right things like that since we don't have such email address. So I'm going to send this from my email address so you can click on this lookup here and make sure you choose your user. 
* So the 'To' :- to address here in the to obviously you cannot choose like 'From' because if you do like this these are the static values. So you have to pick the value dynamically. So you should pick it from the form assistant from right side which allows you to choose dynamic values depending upon the record. 'Lookup for' = Owning User. Down side =  Manager
* Here we are working with the expense request. That entity you can see in this dropdown and you can also access other entities related to expense request. So these are all the entities that are related to the current record expense request. Anyway, I'm gonna choose expense request here and I should send this to, to address should be one of the users, right? So we don't have any manager field on the expense request, but how do you know the manager manager lookup is available on the users?
* On the owner of the expense request. So what I will do is I will go to expense request here and I go to the owning user here, which is nothing but a related entity of our current record, which is expense request. Click on owning user. Now you see the properties of user entity. So now we have the manager here. 
* Just observe, guys, you know how I'm navigating to the related record. First, in the first dropdown, you need to choose the owning user, which is the owner of the current record. Within that, you can access the attributes. I'm going to choose manager there and click add here. And click okay. So this is the dynamic value.
* Subject - Pending Approval
* Email Main Part - Hello (Dynamic Value - Name of a person of that record) - form assistant - owning user - manager - add. (yellow background indicate it's a dynamic value).

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/14f7063d-302d-4a77-b538-64042e3219d4)
* Hello dynamic value, new. Expense request has been created by (Dynamic value) - form assistant - expense request, Owner - add - ok
* Thanks, CRM Admin 
* So this is how you can create a dynamic email, guys. And finally, you can save and Activate this & save & Close.
* Go to app - Check owner in expense request which is me - Click & navigate - new window - Right down side written - Manager & blank column. So the manager is empty.
* So from workflow, if you see while composing the email within the workflow, we accessed manager of owner of the expense request. If I create expense request with my username, so it will throw exception because there is no manager field here. 
* So what I will do is for test, I will make someone else as manager to me.
* Let's say Rick Smith is manager to me and save it. Oh, because, you know, I'm in the top business unit and Rick Smith is in the child business unit, so it is not possible. So what I will do is I will change the Rick Smith business unit. Discard the changes. First change the Rick Smith business unit here and you can reassign. So I'll make the route business unit here. Route business unit is Northwind CRM. And let us say that Rick is not reporting to me. I'm reporting to Rick. So I just clear this box. This is good. Save this record. Now I have to make Rick as my manager, I go to users here. Go to my user. And go to the manager here. Now you can make Rick manager. That's it.
* Go to app - Create new record - Now we can test it, right? If you go back to the system jobs and you see the status of the log record. Yeah, now you can see. Record got created. And there is an email here. So in order to see the emails here, you need to, you know, edit the sitemap and add the activities here.
* Go to app - edit app - site map - Add sub area - Activities - right side - General -  Entity - Activity - Save & publish. Once you publish it, make sure you reload this app.
* Now you see all activities. In fact, activities can include task, fax, email. Right. What I will do is I will go to email here and go to all emails. And now you see there are outgoing emails here. So if you open one of the email. And you can see the email is sent to the Rick because Rick is my manager and it says that a new expense request has been created by it's my name here. It is using dynamic values and inserting those values inside the text.

* This is how you create a emails by using a classic workflows. Remember, you can also send out emails by using Microsoft Flow or Microsoft Power Automate, which Microsoft is suggesting. So if you go here, it says that we recommend using Microsoft Flow instead of background workflows.

* **Auto populate Workflow**

* And if you go to the entities and fields on the expense request entity, there is an attribute called approval date. Approval date is nothing but the date on which the record got approved. So we have to automatically populate it based on when the status is changed to approved. So if you want to do this, obviously we have to create a new workflow.
* Requirement - A workflow that Populates Approval Date automatically when the record is approved by the manager.
* What is the trigger point here is status update.
* Create new workflow - Trigger option - start when - Records field change -  Status reason other wise can select when record status change.
* Add Step - Check Condition - Click to configure - 
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/247cc054-68e9-441c-a104-904e26b60028)

* Save & Close - select this row and click add step - Update Record - Set Properties - Click on approval date label - form assistant - Before - Expense request - Approval date - add ok - save - activate - check on app - add record & refresh it few times as it runs on background so take few seconds to update.

* **Wait Condition**
* it will wait until this condition is satisfied. It is like a stopping the program execution at this point of time until the condition, whatever condition you write here, that is satisfied and when that is satisfied, then it will execute statement two and will come out of a wait condition and execute statement three. So in the wait condition, we are stopping the execution at this statement and will wait until the condition is satisfied, no matter you know, how much time it will take. The condition may be satisfied maybe, let's say after one hour or after a day or after a month also. So we are waiting until that point. Then only we are executing. Statement 2.
* When are we going to use wait condition? = 

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/4afc7583-4872-4b67-ad6f-e19b7193405a)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/4c2ee190-2fe9-49a4-9f76-81dfb9ea9bdb)

* Create 1 task then add wait condition after wait add first task name as above and fill all details & add another task.


* **Timeout Condition**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/259bb6c4-b7cc-4f82-9762-f2deae5b1286)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/0dd9dc9d-1cc3-4633-b731-1e0c503aa1b0)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/b0fa06ab-e215-4c47-b0ec-8997ae5817e5)
* For timeout - select wait condition - go inside process - timeout

* **Introduction to BPF**
* So far we discussed workflows, which is one type of process and the other type of process is a business process flow. Unlike workflows, these business process flows are visible in the UI. So these business process flows. In short, we call BPF.
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/945e380f-284b-494b-8668-9861e30ec673)
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/84fdc92b-b671-4a1d-8d6e-757684384fb7)
* These are used to guide users through a series of business processes within the system. Each business process flow contains a series of stages, and each stage again contains a steps to complete.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/7b60cc8c-c121-4628-8515-4c64de935121)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/b02fe6b4-48e6-4f4c-bf7f-a9e7ab8e6e90)

* So why do we use business process flows? We discussed that business process flows guide the people to work done very easily and also provides streamlined user experience that leads the people through the processes their organization has defined for interactions.
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/f4b5748a-32c7-41ab-9615-88add196b220)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/77664306-c96a-420f-b8da-ab0bee4344ab)

* And here I have two options. One is a business process flow, which is classic, and the other one is run process. As task flow, do not select task flow because task flows are not being used anymore. So don't worry about this second option here. Always choose the first option.

 
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/26aa910a-5d00-4f47-9c31-899f4ef4b682)

* It will open the UI where you can design the stages. So this is a business process flow designer. On the right hand side, you see components. All you have to do is simply drag and drop.

* **BPF Extensions**

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/eca59f11-abb4-4183-adea-d0f66bf80d67)

* What you can do is we have something called workflow and action steps.? = Action step is nothing but actions which we haven't discussed. So actions are similar to workflows, so you can even trigger workflows and actions on stage entry on stage exit also. So instead of triggering on create record or on update of attribute, you can also run the workflows on stage entry on stage exit.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/531e6ade-b8f8-46f1-8763-64f905085502)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/39d4fdac-b8b3-484d-9a64-a0602af2e5f6)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/2fac4d65-a382-4986-b313-a069885e6a9d)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/31d9e338-b57f-4459-aad5-25d30b11c4ca)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/4bbea9d8-f209-4c67-a1ba-657fb83e33f0)


### Introduction of Processes (As Documentation)

### Power Automate

* **Important changes (deprecations) in Power Automate**

* Microsoft has deprecated the Dynamics 365 connector and introduced the new connector called "Microsoft Dataverse."

* The Microsoft Dataverse connector is the latest one, and it comes with all the new features, performance improvements, and enhancements that Microsoft has developed. So, when building a new Microsoft Power Automate flow, make sure to use the "Microsoft Dataverse" connector to get the best experience and the latest capabilities.

* Here's a list of updates for all the Microsoft Dataverse connectors:

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/acf94f5e-1042-45d8-b09d-410c36ed71ea)

* Earlier, we used to call it Microsoft Flow. Now brand Microsoft Flow is no more. We are calling it Power automate. And if you remember this correctly, Power Automate is part of Microsoft Power platform. Power Automate is online workflow and integration service. So this is the important keyword to remember.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/53941b56-28a0-46bf-af8d-d75cbab74271)

* What is an integration service here? = For example, you can take data from one application and you can push the data to other application. So you can connect not only Microsoft applications, but also a lot of other applications. You can push data from one application and other applications can receive the data.

* **Connectors**

* So if you go to connectors. Connectors are nothing but the applications to which you can connect your flow. And there are hundreds of connectors guys, and there are Microsoft connectors and non-Microsoft connectors also such as Twitter. And if you scroll down, you can see applications like Google and you can see things like Slack GitHub. So these are all the other applications. So basically all these applications can be integrated by using flows.

* One example I can give you now, for example, let's say when someone tweets it, then you want to store that tweet within Dynamics 365. Yes, that is possible without writing a single line of code because you can leverage Twitter connector in that case.

* And also you can leverage dynamics 365. So if you search here, you can find Dynamics 365 Connector. This is the dynamic 365 connector. If you open the connector here, every flow has something called trigger guys. It is similar to our classic workflows. If you try to recollect classic workflow and that can be started from a trigger, right? So here also you can trigger flow from these actions within dynamics. For example, when a record is created, when a record is deleted, updated, and when a record is created slash updated.

* A Power Platform connector allows the underlying service to talk to Microsoft Power Automate, Microsoft Power Apps, and Azure Logic Apps. It provides a way for users to connect their accounts and leverage a set of prebuilt actions and triggers to build their apps and workflows.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/f7c49d54-ae02-4ad0-9b5e-c8a41affb168)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/920e6b5f-5537-4769-99c0-32af9ce92144)

* **Connectors architecture**

* Each connector offers a set of operations classified as actions and triggers. Once you connect to the underlying service, these operations can be easily leveraged within your apps and workflows.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/069e0541-52ce-4aa7-b5ec-f9849787ca74)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e7455a3c-7e48-42fb-8b69-d3240d25d6ec)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/77b574f5-d392-4c61-b578-f784c1bb1a24)





* **Types of Flow**

1. Cloud flows
2. Desktop flows
3. Business process flows

1. Cloud Flows - Create a cloud flow when you want your automation to be triggered either automatically, instantly, or via a schedule.
![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/58a1a858-f367-4589-8568-32ba37e94628)

1. One is automated flow, which works based on the trigger. You can read this triggered by a designated event and instant flow.
2. this instant flow is nothing but like an on demand. So you have to click the button. Then only it will fire.
3. the scheduled work flow is that runs it is scheduled interval that you can schedule.
4. UI flow is something which uses robotic process automation. This is a bit advanced and this is something new which has been introduced recently.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/c58daadd-18e9-4286-a4e9-9b85ba55e2c4)

* **Find your flows easily**
* You might have a need to find a flow within a large number of flows. Finding your flows is easy—just use the search box on the Cloud flows, Desktop flows, or Shared with me tab to display only flows that match the search terms you enter.

* **Note** - The search filter finds only flows that have been loaded into the page. If you don't find your flow, try selecting Load more at the bottom of the page.

* **More options to find your flow**
* If you can't find your flow, try one of the options in the following table.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/131ef457-58a5-48ea-bb25-cafd70e0576e)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/9639d953-8d90-4753-9783-47194eec5143)

* **Cloud Flow Designer**

* The following screenshot shows the features of the AI-powered cloud flows designer.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/b783583b-de5d-4f46-8b81-17cb92e2b415)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/2e95a20b-f0bb-4713-8f4e-3750ea4be767)

* **Triggers**

* A trigger is an event that starts a cloud flow. For example, you want to get a notification in Microsoft Teams when someone sends you an email. In this case, receiving an email is the trigger that starts this flow.
* Power Automate offers connectors to services such as SharePoint and Outlook. Most connectors offer prebuilt triggers that you can use to start your flows. Here's a partial look at the triggers that Office 365 Outlook connector provides by default.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/4b171d29-30ed-4224-ad95-9cb690f5ae96)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d8fdbba9-818d-4cbf-b442-3bc94d20dcc0)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/050cb032-3f76-4bc2-ab3d-151c47ef4679)

* **how to integrate Power Automate flows with Dataverse?**

* With Microsoft Dataverse, you can store and manage data for business applications and integrate natively with other Microsoft Power Platform services like Power BI, Power Apps, Microsoft Copilot Studio, and AI Builder from your cloud flows.

* The Microsoft Dataverse connector provides several triggers to start your flows and many actions that you can use to create or update data in Dataverse while your flows run. You can use Dataverse actions even if your flows don't use a trigger from the Dataverse connector.

* Use the Microsoft Dataverse connector to create cloud flows that start when data changes in Dataverse tables and custom messages. For example, you can send an email whenever a row gets updated in Dataverse.

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/371d9c5d-773b-4185-87f8-f559710b55b2)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/9963787c-4128-40f0-affe-776918001f73)

* **Trigger flows when a row is added, modified, or deleted**

* The When a row is added, modified or deleted trigger runs a flow whenever a row of a selected table and scope changes or is created.

* The following information is required to use the When a row is added, modified or deleted trigger.
1. Trigger condition
2. Table name
3. Scope

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/990f3976-8577-4df1-9302-9de52b671315)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/16d7c970-7867-4e38-89c1-54e20c5d9b27)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/159c3a6c-8459-46b2-b0e3-d9866e9afe01)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/f9950c24-48bf-4eea-92d3-1b4a4df0a105)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/d33f3024-3a8a-40aa-a491-1ba3c5eb6eb6)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/cd65a27c-81cb-4eb9-89ac-638567a3fe6c)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/8b4ae79f-6138-4d9c-9851-027b734992bd)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/41024056-6d8a-40ba-a332-e1b4dda21ba7)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/7ea55bd0-726a-445e-9d98-05924d2d4f0a)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/deb19146-c7b9-4b90-9f48-69d9414e5eac)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/a389dd19-8e64-47dc-8d7a-d699ff3cc0fd)





### Variable Actions

