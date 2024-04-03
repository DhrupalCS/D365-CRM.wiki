### Dynamics 365
* Microsoft Dynamics 365 is an enterprise business suite by Microsoft.

### Microsoft Dynamics 365 CRM - Customer Relationship Management

* Microsoft Dynamics 365 (CRM) is a Enterprise Business Solution by Microsoft.

* **It includes:**

1. Microsoft Dynamics 365 For **Sales **to help companies improve Sales.
2. Microsoft Dynamics 365 For **Customer Service** to help companies improve their customer support & experience.'
3. Microsoft Dynamics 365 For **Project Service Automation** for managing end to end projects and
4. Microsoft Dynamics 365 For **Field Service** to manage Mobile workforce of the companies.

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

### Create new Environment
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

### Introduction to Dataverse (Formerly known as CDS)
* **Terminology changes in Dataverse**
* Microsoft has updated the terminology. Common Data Service (CDS) has been renamed to Microsoft Dataverse
* There are no more entities, attributes, records, etc. Here is a list of all the terminology updates:

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/22c1d389-8a9b-40c4-b8eb-09cd9473d656)

### Components of Dataverse

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/ced0c06b-9ac4-4716-a00a-8e60f3756ff2)

![image](https://github.com/DhrupalCS/D365-CRM/assets/138115821/e729e60d-ca63-4ee3-a768-3cf081403cae)

### Solutions/common data service solution.
* A solution is a group of configurations or customizations of common data service components.
* Solutions are used to transport apps and components from one environment to another or to apply a set of customizations to existing apps.
* A solution can contain one or more apps as well as other components such as site maps, tables, processes, web resources, choices, flows, and more.
* The main use of a solution is if you have multiple instances.