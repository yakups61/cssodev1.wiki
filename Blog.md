<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blogs</title>
    <link rel="stylesheet" a href="odev1.css">
    <style>
        input[type=text],
        select {
            width: 100%;
            padding: 12px 20px;
            margin: 8px 0;
            display: inline-block;
            border: 1px solid #ccc;
            border-radius: 4px;
            box-sizing: border-box;
        }

        input[type=submit] {
            width: 100%;
            background-color: #4CAF50;
            color: white;
            padding: 14px 20px;
            margin: 8px 0;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }

        input[type=submit]:hover {
            background-color: #45a049;
        }

        div {
            border-radius: 5px;
            background-color: #f2f2f2;
            padding: 20px;
        }
    </style>
</head>


<body>
    <h1 style="text-align: center; font-size:30px;">Wagon Severler</h1>

    <div class="topnav">
        <a class="active" href="sayfa1.html">Hakkımızda</a>
        <a href="sayfa3.html">Blog</a>

    </div>
    <p style="text-align: center; font-size: 18px; color: darkolivegreen;">Türkiyede'ki wagon araç severlerin bir araya
        geldiği, arabaları
        hakkında sohbet
        ettiği,
        araçlarında yaşadıkları
        sorunlara çözüm arayıp birbirleriyle paylaştıkları sitemize hoş geldiniz.
    </p>



    <h3>Blog Kayıt</h3>

    <div>
        <form action="/action_page.php">
            <label for="fname">Adınız Soyadınız</label>
            <input type="text" id="fname" name="firstname" placeholder="Your name..">

            <label for="lname">Aracanız</label>
            <input type="text" id="lname" name="lastname" placeholder="Your last name..">

            <label for="country">Yaşadığınız Ülke</label>
            <select id="country" name="country">
                <option value="australia">Australia</option>
                <option value="canada">Canada</option>
                <option value="usa">USA</option>
                <option value="turkiye">Türkiye</option>
                <option value="greece">Yunanistan</option>
                <option value="bosna">Bosna Hersek</option>
            </select>

            <input type="submit" value="Submit">
        </form>
    </div>

</body>


</html>