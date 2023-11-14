# API SIMONEV
## Spesifikasi Teknis

### 1. End point : POST/api/tahapan
### Request parameter :
- uraian : text
- keterangan : text (nullable)

Penjelasan :
Endpoint ini digunakan untuk menyimpan data tahapan baru ke database.

Skenario gagal :

a. Request tidak menyertakan data yang diharuskan
|Request Body||
|-|-|
|Response Body|```
{
	"status":"OK",
	"message":"Barang berhasil di-unset favorite semuanya",
	"success":["s","u","t","a","b","c"],
	"fail":[]
}
```|

|Status Code|400|

b. Server tidak berhasil melakukan proses penyimpanan
|Request Body||
|-|-|
|Response Body||
|Status Code|500|

Skenario Sukses :
|Request Body||
|-|-|
|Response Body||
|Status Code|200|

### 2. End point : PUT/api/tahapan
Request parameter :
- id
- uraian : text
- keterangan : text (nullable)

Penjelasan :
Endpoint ini digunakan untuk update data tahapan yang sudah ada di database.

Skenario gagal :

a. Request tidak menyertakan data yang diharuskan

|Request Body||
|-|-|
|Response Body|
|Status Code|400|

b. Request tidak menyertakan id yang valid
|Request Body||
|-|-|
|Response Body||
|Status Code|404|

Skenario Sukses :
|Request Body||
|-|-|
|Response Body||
|Status Code|200|

### 3. End point : GET/api/tahapan
Request parameter :
- id

Penjelasan :
Endpoint ini digunakan untuk mengambil detail data tahapan berdasarkan id tahapan.

Skenario gagal :

a. Request tidak menyertakan data yang diharuskan
|Request Body|Kosong|
|-|-|
|Response Body||
|Status Code|400|

b. Request tidak menyertakan id yang valid
|Request Body||
|-|-|
|Response Body||
|Status Code|404|

Skenario Sukses :
|Request Body||
|-|-|
|Response Body||
|Status Code|200|

### 4. End point : DELETE/api/tahapan
Request parameter :
- id

Penjelasan :
Endpoint ini digunakan untuk menghapus data tahapan berdasarkan id tahapan dari database.

Skenario gagal :

a. Request tidak menyertakan data yang diharuskan
|Request Body|Kosong|
|-|-|
|Response Body||
|Status Code|400|

b. Request tidak menyertakan id yang valid
|Request Body||
|-|-|
|Response Body||
|Status Code|404|

Skenario Sukses :
|Request Body|
![image](https://github.com/fitra-ng/eclassUNIKU/assets/26739562/da908d26-6e3c-4724-84cf-84e4df52c4f2)
|
|-|-|
|Response Body||
|Status Code|200|

### 5. End point : GET/api/tahapans
Request parameter : tidak ada

Penjelasan :
Endpoint ini digunakan untuk mengambil seluruh data tahapan yang tersimpan di database.

Skenario Sukses :
|Request Body|Kosong|
|-|-|
|Response Body||
|Status Code|200|


