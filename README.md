# Agricultural Assistance Mall (final-year project)

A platform for selling farm products directly from farmers to buyers: a WeChat mini program for shopping, a web admin panel for managing the data, and a Java back end. This was my BSc final-year project at Inner Mongolia Normal University (2025).

## What is in this repository

| Folder | Contents |
|---|---|
| `ssmh27ly/` | The complete project source, a Maven `war` project. The Java back end is in `src/main/java`, the Vue admin panel in `src/main/webapp/admin`, and the UniApp mini program in `src/main/webapp/front`. |
| `mp-weixin/` | The compiled WeChat mini program (the build output of the UniApp source). Open this folder in WeChat DevTools. |

`ssmh27ly` is the project code name. It is also the database name and the Tomcat context path.

## What the system does

- **Three roles**: administrator, farmer and user. Each role sees its own menus.
- **Products**: farmers publish products under categories. Users browse, search, comment on and save products.
- **Shopping**: cart, delivery addresses and orders. An order can be unpaid, paid, shipped, completed, cancelled or refunded.
- **Balance**: users top up a balance and pay for orders from it. The top-up is simulated; there is no payment gateway.
- **Consultation**: a user sends a question about a product and the farmer replies.
- **News**: the administrator publishes news about farm products.

## Tech stack

| Part | Technology |
|---|---|
| Back end | Java, Spring 5, Spring MVC, MyBatis-Plus, Druid connection pool, MySQL; packaged as a `war` for Tomcat |
| Admin panel | Vue 2, Element UI, axios, ECharts |
| Mini program | UniApp (Vue), compiled to a WeChat mini program |

## How a request is handled

1. After login the client keeps a token and sends it in the `Token` request header.
2. `AuthorizationInterceptor` looks the token up in the `token` table. A token is a 32-character random string and expires after one hour. Without a valid token the reply is `401`.
3. The controller calls a service, the service calls a MyBatis-Plus mapper, and the mapper runs the SQL.
4. Service methods run inside a transaction (Spring AOP, set up in `spring-mybatis.xml`).

## Where to look

| File (under `ssmh27ly/src/main/`) | What it shows |
|---|---|
| `java/com/interceptor/AuthorizationInterceptor.java` | the token check on every request |
| `java/com/service/impl/TokenServiceImpl.java` | how a token is created and when it expires |
| `java/com/controller/YonghuController.java` | user login, registration and password reset |
| `java/com/controller/OrdersController.java` | the order endpoints |
| `resources/spring/spring-mybatis.xml` | the data source and the transaction rules |
| `webapp/admin/src/utils/menu.js` | the menus for each role |
| `webapp/front/pages/shop-order-confirm/` | how the mini program places an order |

## Database

The back end maps 15 MySQL tables:

| Table | Holds |
|---|---|
| `users`, `nonghu`, `yonghu` | administrators, farmers, users |
| `chanpinfenlei`, `nongchanpin`, `discussnongchanpin` | product categories, products, product comments |
| `cart`, `orders`, `address` | cart items, orders, delivery addresses |
| `storeup` | saved products |
| `zixunxinxi`, `zixunhuifu` | consultations and replies |
| `news` | news |
| `token`, `config` | login tokens, system settings |

The SQL schema file is not in this repository yet.

## How the code was produced

The CRUD code follows one generated pattern. The controllers, services, mappers and entity classes, and the list and edit pages of the admin panel, were produced by a code generator. The generated Java files carry a header dated 26 December 2024.

## Known limitations

These are the problems in the current code, and how I would fix each one.

- **Passwords are stored as plain text**, and a password reset sets a fixed default. Fix: hash passwords with BCrypt and replace the reset with a proper flow.
- **An order is placed step by step from the client**: it creates the order rows, clears the cart and updates the balance in separate requests, and the balance is calculated in the front end. Fix: one back-end method that does all of this in one transaction and checks the balance in SQL (`UPDATE ... SET money = money - ? WHERE id = ? AND money >= ?`).
- **Prices and balances use `Float`.** Fix: `DECIMAL` in MySQL and `BigDecimal` in Java.
- **There is no stock field**, so a product can be ordered without limit.
- **The admin login puts the user name and password in the URL.** Fix: send them in the request body, over HTTPS.
- **There are no automated tests.**

## What is not included

- the database schema and data
- build output: `target/`, `admin/dist/`, `front/unpackage/`, `front/h5/`
- sample photos (product pictures, avatars, page backgrounds) and bank and payment logos, because I cannot confirm their licences
- the database password: `config.properties` contains `CHANGE_ME` instead

## Running it locally

You need JDK 8, Maven, MySQL, Tomcat and Node.js, and the database, which is not included here.

1. Create a MySQL database named `ssmh27ly` and import the schema.
2. Put your MySQL user name and password in `ssmh27ly/src/main/resources/config.properties`.
3. Run `mvn package` in `ssmh27ly/` and deploy `target/ssmh27ly.war` to Tomcat. The back end is then at `http://localhost:8080/ssmh27ly/`.
4. Admin panel: in `ssmh27ly/src/main/webapp/admin`, run `npm install` and then `npm run serve`.
5. Mini program: open `mp-weixin/` in WeChat DevTools, or open `ssmh27ly/src/main/webapp/front` in HBuilderX.
