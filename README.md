<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gambar Monyet dengan Informasi Tersembunyi</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 20px;
            /* Tambahkan padding bawah yang besar agar bisa di-scroll */
            padding-bottom: 1000px;
        }
        .container {
            max-width: 600px;
            margin: 0 auto;
        }
        img {
            max-width: 100%;
            height: auto;
            border: 3px solid #ccc;
            border-radius: 8px;
            /* Tambahkan kursor pointer untuk menunjukkan gambar dapat diklik */
            cursor: pointer; 
        }
        .info {
            margin-top: 20px;
            padding: 15px;
            background-color: #f0f0f0;
            border-radius: 5px;
            /* Sembunyikan informasi secara default */
            display: none; 
        }
        .scroll-text {
            font-size: 1.2em;
            color: blue;
            margin-bottom: 10px;
            font-weight: bold;
        }
        .password-text {
            font-size: 1.5em;
            color: green;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <div class="container">
        <p class="scroll-text">TEKAN MONYETNYA</p>

        <h1>INI FOTO KAMU BUKAN?</h1>
        <img id="monkey-img" src="https://media.istockphoto.com/id/1024540916/id/foto/monyet-memberikan-jari-tengah-kepada-orang-orang.jpg?s=170667a&w=0&k=20&c=PxTDRbvQIlYg-aQ3n7z0lKDt-4DWD-uu2wwjVjhE50I=" alt="Seekor monyet terlihat sedang menunjuk dengan ekspresi berpikir" onclick="showInfo()">
        
        <p>EITSS</p> <div id="hidden-info" class="info">
            <h2>Informasi Penting:</h2>
            <p class="password-text">Password Wi-Fi: anaksoleh2025</p>
            <p>BAYAR YA</p>
        </div>
        
    </div>

    <div style="margin-top: 900px; color: gray;">
        <p>Anda telah mencapai bagian bawah halaman.</p>
    </div>

    <script>
        // Fungsi JavaScript untuk menampilkan div "info"
        function showInfo() {
            var infoDiv = document.getElementById('hidden-info');
            // Mengubah properti display dari 'none' menjadi 'block' (atau jenis display lainnya)
            infoDiv.style.display = 'block'; 
        }
    </script>

</body>
</html>
