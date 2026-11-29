#Learning Diary TJTP1140 Lassi Lehtinen


# Day 1, 28.10.2026
First day was an introduction to the course. We went through what the course contains and how it is graded, and we voted on the rules for the course together.
 
I have a sales background and I have used Salesforce in my work, so I already knew CRM from the user side (Salesforce). I wanted to learn more about what happens behind it and how the sales data is connected to the rest of the company.
 
# Day 2, 29.10.2026
Today the topic was ERP and CRM. ERP is the back office with one shared database for finance, purchasing, stock and HR. CRM is the front office for customers, so sales, marketing and customer service. When I used Salesforce I mostly saw customers and deals, and the ERP side was not really visible.
 
The lecture started by following one surfboard from the order to the payment. It goes through purchasing, the warehouse, sales, shipping and accounting, so almost every department touches the same product. We also learned the difference between master data, like customers, products and prices, and transaction data, like orders, invoices and payments.
 
The failure cases were interesting. Lidl lost around 500 million euros on an SAP project and Target Canada closed all its stores partly because of bad product data. So the problem is usually not the software but the data and the implementation (So user).
 

# Day 3, 4.11.2026
I came to the classroom but realised that there was nothing happening on site. This day was independent work with videos and two discussion tasks in Moodle, so I did them on my own.
 
The second discussion was about enshittification, which means that platforms first treat users well and later squeeze them for money. I think it can happen to ERP because changing the system is so expensive. One example is SAP ending ECC support in 2027, which pushes customers to S/4HANA and the cloud on SAP's schedule.
 
# Day 4, 5.11.2026
Today we used Dolibarr with SQL and looked at the surf shop data straight from the database with phpMyAdmin. Dolibarr keeps for example products in a table called llx_product and customers and suppliers in llx_societe.
 
I learned that the Dolibarr screens are only one way to see the data, and with SQL you can ask things that the user interface does not show. The queries only work well if the data was put in correctly, which connects back to the messy catalogue from Day 2.
 
 
# Day 5, 11.11.2026
This lecture was about chapters 4-6 of the course book. "The map is not the territory" means that every model of a company is a simplification and leaves something out. ERP is modular, integrated and configurable, but it follows processes while companies are organised by departments, which causes conflicts. The solution is BPR.
 
Chapter 5 compared the IS to planning a city. With weak links and strong ties you can replace one application without breaking the others. The "shanty town" means people using their own devices and their own apps at work. Chapter 6 was about extended and cooperative IS and about IaaS, PaaS and SaaS. In all of these the company is still responsible for its own data.
 
In the row table exercise we played Surf Shop Oy with department cards. In the WhatsApp case I understood the sales side well, because salespeople use whatever is fastest for the customer. I think it is better to bring it into the IS than to ban it, so the customer data does not get lost.
 
# Day 6, 12.11.2026
I was not at this lecture live, so I went through the slides in Moodle afterwards. The topic was web services and what happens when a customer clicks "Buy" in a web shop. The web shop talks to the ERP, the payment provider and the carrier through APIs.
 
From the slides I learned the four HTTP methods GET, POST, PUT and DELETE, which match create, read, update and delete. An API is like a contract between programs that says what you can ask and what you get back. A webhook means that the other system tells you when something happens, so you don't have to keep asking. API keys should only be sent over HTTPS.
 
# Day 8, 19.11.2026, Guest lecture, JYU
I attended the guest lecture by Loviisa. It was about public procurement. Purchases over the national or EU threshold have to be put out to tender, and the national threshold for example for equipment is 60 000 euros. The EU thresholds are checked every two years. There are different procedures, like open and restricted procedure, and some others like negotiated procedure and direct award that need special conditions.
 
Innovative procurement is difficult because the processes are slow and bureaucratic and decisions are made far from IT. Things that help are good planning, accepting risks, iterative requirements, training and communication with stakeholders. It was interesting to see how different buying IT is in the public sector compared to companies.
 
# Day 9, 25.11.2026
It was about open source, forks and the Odoo story. A fork means one project splits into two, for example OpenOffice and LibreOffice or MySQL and MariaDB. People usually fork when the owner changes the rules or they don't trust the owner anymore.
 
Odoo was fully open before 2015 and partner firms made a lot of the add-ons. Then contributors had to sign an agreement, the licence changed and the product was split into a free Community edition and a paid Enterprise edition. This is called open core. For the company it worked well, but the teacher's research shows that 75% of outside developers stopped contributing to Odoo's core within three years.
 
The main thing I learned is that open code does not mean open control. 
