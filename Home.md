<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>LPG Delivery System - Wiki</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 20px;
        }
        h2, h3 {
            color: #2c3e50;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 15px 0;
        }
        table, th, td {
            border: 1px solid #ccc;
        }
        th, td {
            padding: 10px;
            text-align: left;
        }
        ul {
            margin: 0;
            padding-left: 20px;
        }
        .section {
            margin-bottom: 30px;
        }
    </style>
</head>
<body>

<h2>📦 Welcome to the LPG Delivery System Wiki!</h2>

<div class="section">
    <h3>⚙️ Tech Stack</h3>
    <table>
        <tr><th>Layer</th><th>Technology</th></tr>
        <tr><td>Backend</td><td>Spring Boot (Java 17, Spring Boot 3.3.3)</td></tr>
        <tr><td>Logging</td><td>SLF4J</td></tr>
        <tr><td>Database</td><td>MySQL</td></tr>
        <tr><td>Containerization</td><td>Docker</td></tr>
        <tr><td>Build Tool</td><td>Gradle (via <code>./gradlew build</code>)</td></tr>
        <tr><td>Authentication</td><td>JWT with role-based access</td></tr>
    </table>
</div>

<div class="section">
    <h3>🏗️ Modules & Features</h3>
    <ul>
        <li><strong>User Management</strong>
            <ul>
                <li>Role-based access: ADMIN, USER, DELIVERY_PERSON</li>
                <li>JWT-based login and session control</li>
            </ul>
        </li>
        <li><strong>Customer & Cylinder Management</strong>
            <ul>
                <li>Customers can register and view their order history</li>
                <li>Supports two types of cylinders:
                    <ul>
                        <li>Domestic – 14.5 kg</li>
                        <li>Commercial – 18.5 kg</li>
                    </ul>
                </li>
                <li>Cylinders are auto-assigned from available stock</li>
            </ul>
        </li>
        <li><strong>Order Management</strong>
            <ul>
                <li>Customers place orders by selecting cylinder type and capacity</li>
                <li>Orders are placed only if a matching cylinder is available</li>
                <li>Admin can view and filter orders by customer name or phone number</li>
                <li>Users can edit their orders before assignment</li>
            </ul>
        </li>
        <li><strong>Delivery Assignment</strong>
            <ul>
                <li>Admin manually assigns orders to delivery personnel</li>
                <li>Only unassigned orders are eligible for assignment</li>
            </ul>
        </li>
        <li><strong>Dealer & Pincode Integration</strong>
            <ul>
                <li>Customers choose dealers based on their pincode</li>
                <li>Orders are linked to the selected dealer</li>
            </ul>
        </li>
        <li><strong>Feedback System</strong>
            <ul>
                <li>Feedback can be submitted by customers post-delivery</li>
            </ul>
        </li>
        <li><strong>Order Reporting</strong>
            <ul>
                <li>Admin can view orders within a date range, grouped by customer</li>
                <li>Supports filters: start date, end date (more can be added later)</li>
            </ul>
        </li>
    </ul>
</div>

<div class="section">
    <h3>🔐 Security</h3>
    <ul>
        <li>JWT tokens used for authentication and session management</li>
        <li>APIs are protected by role-based access control</li>
    </ul>
</div>

</body>
</html>
