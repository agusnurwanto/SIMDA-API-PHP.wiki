### Setting ODBC DSN di server windows
1. Masuk ke aplikasi Data Source (ODBC) sesuai type windows 32 bit atau 64 bit
1. Pilih tab System DSN
1. Klik tombol Add untuk menambahkan settingan DSN
1. Pilih driver SQL Server
1. Ketikan nama dari settingan DSN dan pilih server (local)
1. Masukan username dan password SQL server dan lain sebagainya
1. Setelah selesai akan muncul nama DSN baru di tab System DSN

### Setting firewall agar membuka port default SQL SERVER 1433
1. Masuk ke aplikasi Windows Firewall
1. Klik Inbound Rules lalu klik New Rule
1. Pilih Port
1. Klik TCP lalu isikan tcp port SQL Server 1433. Sesuaikan port SQL Server sesuai settingan di server jika ada perubahan.
1. Check list Domain, Private dan Public
1. Ketik nama rule dan simpan

### Install dan setting freetds di server linux

1. `sudo apt-get install freetds-common freetds-bin unixodbc php-sybase`
1. Testing koneksi freetds dengan perintah command line
    - gunakan perintah : `tsql -LH 192.12.6.200` (untuk menampilkan detail koneksi ke server dengan port sql server) 
    - contoh : `tsql -S 192.12.1.112 -U sa -D simda_db`
    - contoh untuk server yang menggunakan instaneName dan custom port : `tsql -S "192.12.6.200\BMD" -U sa -D SBMD -p 49157`
    - koneksi berhasil jika DSN ODBC sudah disetting di server windows
    - untuk keluar dari tsql ketik `exit` dan enter
1. `nano /etc/freetds/freetds.conf` tambahkan settingah host di paling bawah file:
```
[hostsimda]
    host = 192.12.1.112
    Port = 1433
    tds version = 8.0
    client charset = UTF-8
    instance = FOO
```
1. `hostsimda` nantinya akan menjadi nama alias dari ip server SIMDA
1. Referensi setting freetds.conf di https://www.freetds.org/userguide/freetdsconf.html

### Install dan setting ODBC driver di server linux

1. `apt install php-odbc libodbc1 unixodbc odbc-mdbtools tdsodbc`
1. Cek apakah extension odbc sudah aktif dengan perintah `php -i | grep PDO`
1. `nano /etc/odbcinst.ini` tambahkan server freetds di paling atas file seperti dibawah ini:
```
[freetds]
Description=MS SQL database access with Free TDS
Driver=/usr/lib/x86_64-linux-gnu/odbc/libtdsodbc.so
Setup=/usr/lib/x86_64-linux-gnu/odbc/libtdsS.so
UsageCount=1
```
### Kode PHP untuk koneksi database SQL-Server

```
$connection = "odbc:DRIVER=freetds;SERVERNAME=hostsimda;DATABASE=simda_db";
try {
        $dbh = new PDO($connection, 'sa', 'password_database_simda');
        $stmt = $dbh->prepare('select tahun,LastDBAplVer from ref_setting');
        $stmt->execute();
        $check_error = $stmt->errorInfo();
        if(!empty($check_error[1])){
                echo json_encode($check_error);
        }else{
                $data = array();
                while ($row = $stmt->fetch()) {
                    $data[] = $row;
                }
                echo json_encode($data);
        }
}catch(PDOException $e){
        echo $e->getMessage();
}
```

### Referensi

- https://askubuntu.com/questions/1099597/how-to-enable-pdo-odbc-on-ubuntu-xampp-in-order-to-connect-to-ms-access-db
- https://youtu.be/tUiaK5fRH7k (How to Configure ODBC to Access a Microsoft SQL Server)
- http://www.mangapul.com/2018/06/setting-windows-firewall-untuk-sql.html
