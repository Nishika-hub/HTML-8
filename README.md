# HTML-8
<!DOCTYPE html>
<html>
<head>
    <title>Greenwood Community Portal</title>
    <style>
        
        body {
            background-color: #e1f5fe; 
            color: #01579b; 
            margin: 0;
            padding: 20px;
        }

        header {
            background-color: #ffffff;
            padding: 20px;
            text-align: center;
            border-bottom: 4px solid #81d4fa;
        }

        nav a {
            margin: 0 15px;
            text-decoration: none;
            color: #0277bd;
            font-weight: bold;
            font-size: 18px;
        }

        section {
            background-color: rgb(255, 215, 129);
            padding: 20px;
            margin-top: 20px;
            border: 1px solid #b3e5fc;
        }

        h2 {
            border-bottom: 2px solid #e1f5fe;
            padding-bottom: 10px;
        }

        
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }

        th, td {
            border: 1px solid #81d4fa;
            padding: 10px;
            text-align: left;
        }

        th {
            background-color: #e1f5fe;
        }

        
        textarea {
            width: 100%;
            height: 80px;
            margin-bottom: 10px;
            border: 1px solid #81d4fa;
        }
    </style>
</head>
<body>

    <header>
        <h1>Grinnell Community Portal</h1>
        <nav>
            <a href="#news">Local News</a>
            <a href="#events">Events</a>
            <a href="#directory">Directory</a>
            <a href="#forum">Resident Forum</a>
        </nav>
    </header>

    <section id="news">
        <h2>Latest Community News</h2>
        <ul>
            <li><strong>Park Renovation:</strong> The central park will remain closed for maintenance this Sunday.</li>
            <br>
            <li><strong>Water Supply:</strong> Regular water supply maintenance scheduled for Tuesday.</li>
        </ul>
    </section>

    <section id="events">
        <h2>Upcoming Events</h2>
        <p>Join your neighbors for some fun!</p>
        <img src="https://i.pinimg.com/1200x/b7/2c/6c/b72c6c7c31737c757f860eb57a732839.jpg" width="100%" alt="Event Banner">
        <ul>
            <li>Summer Fair - July 15th</li>
            <li>Charity Drive - August 2nd</li>
        </ul>
    </section>

    <section id="directory">
        <h2>Local Business Directory</h2>
        <table>
            <thead>
                <tr>
                    <th>Business Name</th>
                    <th>Service</th>
                    <th>Contact</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Joe's Bakery</td>
                    <td>Fresh Bread & Cakes</td>
                    <td>555-0101</td>
                </tr>
                <tr>
                    <td>Fix-It Hardware</td>
                    <td>Tools & Repairs</td>
                    <td>555-0102</td>
                </tr>
                <tr>
                    <td>City Pharmacy</td>
                    <td>Medicines</td>
                    <td>555-0103</td>
                </tr>
            </tbody>
        </table>
    </section>

    <section id="forum">
        <h2>Resident Forum</h2>
        <p>Have something to say? Post it here.</p>
        <form>
            <label for="username">Your Name:</label><br>
            <input type="text" id="username" name="username"><br><br>

            <label for="topic">Message:</label><br>
            <textarea id="topic" name="topic"></textarea>

            <input type="submit" value="Post Message">
        </form>
    </section>

</body>
</html>
