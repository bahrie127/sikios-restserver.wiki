# **Si-Kios API** #

* Untuk keperluan testing. install Rest Console di google Chrome.
* Masuk ke Webstore chrome dan cari rest console, atau klik link dibawah ini :
* https://chrome.google.com/webstore/detail/rest-console/cokgbflfommojglbmbpenpphppikmonn?utm_source=chrome-ntp-icon
* Selanjutnya untuk testing, masukan data seperti yang ada di wiki.

## **Kios :** ##
### Save Kios ###
* URL : http://103.246.107.74:8080/sikios/kios
* Request Method : POST
* Content-Type : application/json
* Body :

```
#!json

{
    "email": "email@email.com",
    "namaKios": "namaKos",
    "namaPemilik": "namapemilik",
    "nomorHp": "08888888888",
    "alamatKios": "jalan jalan jalan",
    "expiredDate": 1380474000000 
}
```
* ket:expiredDate dalam bentuk timemilisecond
* Respose:

```
#!json

{
    "message": "Sukses Save Kios com.blung.sikios.domain.Kios@dd7c68e1",
    "status": "oke",
    "data": {
        "id": 4,
        "email": "email@email.com",
        "namaKios": "namaKos",
        "namaPemilik": "namapemilik",
        "nomorHp": "08888888888",
        "alamatKios": "jalan jalan jalan",
        "expiredDate": 1380474000000
    },
    "success": true
}
```

### Update Kios. ###
* URL : http://103.246.107.74:8080/sikios/kios
* Request Method : PUT
* Content-Type : application/json
* Body :

```
#!json

{
    "id": 3,
    "email": "email@email.com",
    "namaKios": "namaKos",
    "namaPemilik": "namapemilik",
    "nomorHp": "08888888888",
    "alamatKios": "jalan jalan jalan",
    "expiredDate": 1380474000000 
}
```
* Response:

```
#!json

{
    "message": "Sukses Update Kios com.blung.sikios.domain.Kios@c69bbbd7",
    "data": {
        "id": 4,
        "email": "editemail@email.com",
        "namaKios": "editnamaKos",
        "namaPemilik": "editnamapemilik",
        "nomorHp": "08888888888",
        "alamatKios": "jalan jalan jalan",
        "expiredDate": 1380474000000
    },
    "success": true
}
```

### Delete Kios. ###
* URL : http://103.246.107.74:8080/sikios/kios?id=4
* Request Method : DELETE
* Content-Type : application/json
* Example Response :

```
#!json

{
    "message": "Sukses Delete Kios com.blung.sikios.domain.Kios@c69bbbd7",
    "success": true
}
```


### Get All Kios. ###
* URL : http://103.246.107.74:8080/sikios/kios
* Request Method : GET
* Content-Type : application/json
* Example Response :

```
#!json

[{
    "id": 1,
    "email": "a",
    "namaKios": "a",
    "namaPemilik": "a",
    "nomorHp": "a",
    "alamatKios": "a",
    "expiredDate": 1380474000000
}, {
    "id": 2,
    "email": "b",
    "namaKios": "b",
    "namaPemilik": "b",
    "nomorHp": "b",
    "alamatKios": "b",
    "expiredDate": 1380474000000
}, {
    "id": 3,
    "email": "b",
    "namaKios": "b",
    "namaPemilik": "b",
    "nomorHp": "b",
    "alamatKios": "b",
    "expiredDate": 1380474000000
}]
```

### Count Kios. ###
* URL : http://103.246.107.74:8080/sikios/kios/count
* Request Method : GET
* Content-Type : application/json
* Example Response : 

```
#!json

3
```

## **Supplier :** ##
### Save Supplier ###
* URL : http://103.246.107.74:8080/sikios/supplier
* Request Method : POST
* Content-Type : application/json
* Body :

```
#!json

{
    "nama": "PT Sari Raya",
    "kios": {
        "id": 1 
          },
    "alamat": "Jalan Macan 2",
    "telp": "085640000001",
    "contact": "arwan"
}
```

* Respose:

```
#!json

{
    "message": "Sukses Save supplier com.blung.sikios.domain.Supplier@8d32e65",
    "status": "oke",
    "data": {
        "id": 3,
        "nama": "PT Sari Raya",
        "kios": {
            "id": 1,
            "namaKios": null,
            "namaPemilik": null,
            "nomorHp": null,
            "email": null,
            "alamatKios": null,
            "expiredDate": null
        },
        "alamat": "Jalan Macan 2",
        "telp": "085640000001",
        "contact": "arwan"
    },
    "success": true
}
```

### Update Supplier. ###
* URL : http://103.246.107.74:8080/sikios/supplier
* Request Method : PUT
* Content-Type : application/json
* Body :

```
#!json

{
    "id": 2,
    "nama": "PT Sari Roti",
    "kios": {
        "id": 1
    },
    "alamat": "Jalan Macan 3",
    "telp": "085640000003",
    "contact": "irwan"
}
```
* Response:

```
#!json

{
    "message": "Sukses Update supplier com.blung.sikios.domain.Supplier@1f301bf2",
    "data": {
        "id": 2,
        "nama": "PT Sari Roti",
        "kios": {
            "id": 1,
            "namaKios": null,
            "namaPemilik": null,
            "nomorHp": null,
            "email": null,
            "alamatKios": null,
            "expiredDate": null
        },
        "alamat": "Jalan Macan 3",
        "telp": "085640000003",
        "contact": "irwan"
    },
    "success": true
}
```

### Get All Supplier. ###
* URL : http://103.246.107.74:8080/sikios/supplier
* Request Method : GET
* Content-Type : application/json
* Example Response :

```
#!json

[{
    "id": 2,
    "nama": "PT Sari Jaya",
    "kios": {
        "id": 1,
        "email": "toko1@gmail.com",
        "namaKios": "Toko1",
        "namaPemilik": "PemilikToko",
        "nomorHp": "085640998889",
        "alamatKios": "Jalan Sawo",
        "expiredDate": 1383152400000
    },
    "alamat": "Jalan Macan",
    "telp": "085640000001",
    "contact": "irwan"
}]
```

### Count Supplier. ###
* URL : http://103.246.107.74:8080/sikios/supplier/count
* Request Method : GET
* Content-Type : application/json
* Example Response : 

```
#!json

1
```

## **Cabang :** ##
### Save Cabang ###
* URL : http://103.246.107.74:8080/sikios/cabang
* Request Method : POST
* Content-Type : application/json
* Body :

```
#!json

{
    "kios": {
        "id": 1
    },
    "namaCabang": "Pasar B",
    "alamatCabang": "jalan Pasar B",
    "active": "Y"
}
```

* Respose:

```
#!json

{
    "message": "Sukses Save Cabang com.blung.sikios.domain.Cabang@eda2fb10",
    "status": "oke",
    "data": {
        "id": 2,
        "kios": {
            "id": 1,
            "email": null,
            "namaKios": null,
            "namaPemilik": null,
            "nomorHp": null,
            "alamatKios": null,
            "expiredDate": null
        },
        "namaCabang": "Pasar B",
        "alamatCabang": "jalan Pasar B",
        "active": "Y"
    },
    "success": true
}
```

### Update Cabang. ###
* URL : http://103.246.107.74:8080/sikios/cabang
* Request Method : PUT
* Content-Type : application/json
* Body :

```
#!json
{
    "id":2,
    "kios": {
        "id": 1
    },
    "namaCabang": "Pasar B",
    "alamatCabang": "jalan Pasar B",
    "active": "N"
}
```
* Response:

```
#!json
{
    "message": "Sukses Update Cabang com.blung.sikios.domain.Cabang@eda2fb05",
    "data": {
        "id": 2,
        "kios": {
            "id": 1,
            "email": null,
            "namaKios": null,
            "namaPemilik": null,
            "nomorHp": null,
            "alamatKios": null,
            "expiredDate": null
        },
        "namaCabang": "Pasar B",
        "alamatCabang": "jalan Pasar B",
        "active": "N"
    },
    "success": true
}
```

### Get All Cabang. ###
* URL : http://103.246.107.74:8080/sikios/cabang
* Request Method : GET
* Content-Type : application/json
* Example Response :

```
#!json

[{
    "id": 1,
    "kios": {
        "id": 1,
        "email": "toko1@gmail.com",
        "namaKios": "Toko1",
        "namaPemilik": "PemilikToko",
        "nomorHp": "085640998889",
        "alamatKios": "Jalan Sawo",
        "expiredDate": 1383152400000
    },
    "namaCabang": "Pasar A",
    "alamatCabang": "jalan Pasar A",
    "active": "Y"
}]
```

### Count Cabang. ###
* URL : http://103.246.107.74:8080/sikios/cabang/count
* Request Method : GET
* Content-Type : application/json
* Example Response : 

```
#!json

1
```

## **Karyawan :** ##
### Save Karyawan ###
* URL : http://103.246.107.74:8080/sikios/karyawan
* Request Method : POST
* Content-Type : application/json
* Body :

```
#!json
{
    "password": "suryanto",
    "nomorHp": "085641223334",
    "active": "Y",
    "namaKaryawan": "Suryanto",
    "cabang": {
        "id": 1
    },
    "jabatan": "BOS"
}
```
* jenis-jenis jabatan:BOS,KARYAWAN,TUKANG_BERSIH.
* Respose:

```
#!json
{
    "message": "Sukses Save Karyawan com.blung.sikios.domain.Karyawan@bd65198e",
    "status": "oke",
    "data": {
        "id": 2,
        "password": "suryanto",
        "nomorHp": "085641223334",
        "active": "Y",
        "namaKaryawan": "Suryanto",
        "cabang": {
            "id": 1,
            "kios": null,
            "namaCabang": null,
            "alamatCabang": null,
            "active": null
        },
        "jabatan": "BOS"
    },
    "success": true
}
```

### Update Karyawan. ###
* URL : http://103.246.107.74:8080/sikios/karyawan
* Request Method : PUT
* Content-Type : application/json
* Body :

```
#!json
{
    "id":2,
    "password": "suryanto",
    "nomorHp": "085641223334",
    "active": "Y",
    "namaKaryawan": "Suryanto",
    "cabang": {
        "id": 1
    },
    "jabatan": "KARYAWAN"
}
```
* Response:

```
#!json
{
    "message": "Sukses Update Karyawan com.blung.sikios.domain.Karyawan@bc1bf0de",
    "data": {
        "id": 2,
        "password": "suryanto",
        "nomorHp": "085641223334",
        "active": "Y",
        "namaKaryawan": "Suryanto",
        "cabang": {
            "id": 1,
            "kios": null,
            "namaCabang": null,
            "alamatCabang": null,
            "active": null
        },
        "jabatan": "KARYAWAN"
    },
    "success": true
}
```

### Get All Karyawan. ###
* URL : http://103.246.107.74:8080/sikios/karyawan
* Request Method : GET
* Content-Type : application/json
* Example Response :

```
#!json
[{
    "id": 1,
    "password": "suryan",
    "nomorHp": "085641223334",
    "active": "Y",
    "namaKaryawan": "Suryan",
    "cabang": {
        "id": 1,
        "kios": {
            "id": 1,
            "email": "toko1@gmail.com",
            "namaKios": "Toko1",
            "namaPemilik": "PemilikToko",
            "nomorHp": "085640998889",
            "alamatKios": "Jalan Sawo",
            "expiredDate": 1383152400000
        },
        "namaCabang": "Pasar A",
        "alamatCabang": "jalan Pasar A",
        "active": "Y"
    },
    "jabatan": "TUKANG_BERSIH"
}]
```

### Count Karyawan. ###
* URL : http://103.246.107.74:8080/sikios/karyawan/count
* Request Method : GET
* Content-Type : application/json
* Example Response : 

```
#!json

1
```

## **Pembelian :** ##
### Save Pembelian ###
* URL : http://103.246.107.74:8080/sikios/pembelian
* Request Method : POST
* Content-Type : application/json
* Body :

```
#!json
{
    "total": 2000000,
    "supplier": {
        "id": 2,
        "nama": "PT Sari Roti",
        "kios": {
            "id": 1,
            "email": "toko1@gmail.com",
            "namaKios": "Toko1",
            "namaPemilik": "PemilikToko",
            "nomorHp": "085640998889",
            "alamatKios": "Jalan Sawo",
            "expiredDate": 1383152400000
        },
        "alamat": "Jalan Macan 3",
        "telp": "085640000003",
        "contact": "irwan"
    },
    "cabang": {
        "id": 1,
        "kios": {
            "id": 1,
            "email": "toko1@gmail.com",
            "namaKios": "Toko1",
            "namaPemilik": "PemilikToko",
            "nomorHp": "085640998889",
            "alamatKios": "Jalan Sawo",
            "expiredDate": 1383152400000
        },
        "namaCabang": "Pasar A",
        "alamatCabang": "jalan Pasar A",
        "active": "Y"
    },
    "tanggal": 1380560400000,
    "keterangan": "",
    "detailPembelians": [{
 
        "hargaBeli": 2000,
        "stok": 50,
        "barang": {
            "id": 1,
            "nama": "Rinso",
            "supplier": {
                "id": 2,
                "nama": "PT Sari Roti",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 3",
                "telp": "085640000003",
                "contact": "irwan"
            },
            "hargaJual": 1500,
            "hargaBeli": 1000,
            "stok": 50
        }
    }, {
 
        "hargaBeli": 1000,
        "stok": 30,
        "barang": {
            "id": 2,
            "nama": "Krupuk",
            "supplier": {
                "id": 2,
                "nama": "PT Sari Roti",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 3",
                "telp": "085640000003",
                "contact": "irwan"
            },
            "hargaJual": 2500,
            "hargaBeli": 2000,
            "stok": 20
        }
    }],
    "hutangs": [{
 
        "supplier": {
            "id": 2,
            "nama": "PT Sari Roti",
            "kios": {
                "id": 1,
                "email": "toko1@gmail.com",
                "namaKios": "Toko1",
                "namaPemilik": "PemilikToko",
                "nomorHp": "085640998889",
                "alamatKios": "Jalan Sawo",
                "expiredDate": 1383152400000
            },
            "alamat": "Jalan Macan 3",
            "telp": "085640000003",
            "contact": "irwan"
        },
        "sisa": 300000,
        "jatuhTempo": 1388422800000
    }, {
 
        "supplier": {
            "id": 3,
            "nama": "PT Sari Raya",
            "kios": {
                "id": 1,
                "email": "toko1@gmail.com",
                "namaKios": "Toko1",
                "namaPemilik": "PemilikToko",
                "nomorHp": "085640998889",
                "alamatKios": "Jalan Sawo",
                "expiredDate": 1383152400000
            },
            "alamat": "Jalan Macan 2",
            "telp": "085640000001",
            "contact": "arwan"
        },
        "sisa": 500000,
        "jatuhTempo": 1383152400000
    }]
}
```

* Respose:

```
#!json
{
    "message": "Sukses Save Pembelian com.blung.sikios.domain.Pembelian@23abf3e",
    "status": "oke",
    "data": {
        "id": 3,
        "total": 2000000,
        "hutangs": [{
            "id": 3,
            "supplier": {
                "id": 2,
                "nama": "PT Sari Roti",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 3",
                "telp": "085640000003",
                "contact": "irwan"
            },
            "sisa": 300000,
            "jatuhTempo": 1388422800000
        }, {
            "id": 4,
            "supplier": {
                "id": 3,
                "nama": "PT Sari Raya",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 2",
                "telp": "085640000001",
                "contact": "arwan"
            },
            "sisa": 500000,
            "jatuhTempo": 1383152400000
        }],
        "detailPembelians": [{
            "id": 3,
            "hargaBeli": 2000,
            "stok": 50,
            "barang": {
                "id": 1,
                "nama": "Rinso",
                "supplier": {
                    "id": 2,
                    "nama": "PT Sari Roti",
                    "kios": {
                        "id": 1,
                        "email": "toko1@gmail.com",
                        "namaKios": "Toko1",
                        "namaPemilik": "PemilikToko",
                        "nomorHp": "085640998889",
                        "alamatKios": "Jalan Sawo",
                        "expiredDate": 1383152400000
                    },
                    "alamat": "Jalan Macan 3",
                    "telp": "085640000003",
                    "contact": "irwan"
                },
                "hargaJual": 1500,
                "hargaBeli": 1000,
                "stok": 50
            }
        }, {
            "id": 4,
            "hargaBeli": 1000,
            "stok": 30,
            "barang": {
                "id": 2,
                "nama": "Krupuk",
                "supplier": {
                    "id": 2,
                    "nama": "PT Sari Roti",
                    "kios": {
                        "id": 1,
                        "email": "toko1@gmail.com",
                        "namaKios": "Toko1",
                        "namaPemilik": "PemilikToko",
                        "nomorHp": "085640998889",
                        "alamatKios": "Jalan Sawo",
                        "expiredDate": 1383152400000
                    },
                    "alamat": "Jalan Macan 3",
                    "telp": "085640000003",
                    "contact": "irwan"
                },
                "hargaJual": 2500,
                "hargaBeli": 2000,
                "stok": 20
            }
        }],
        "supplier": {
            "id": 2,
            "nama": "PT Sari Roti",
            "kios": {
                "id": 1,
                "email": "toko1@gmail.com",
                "namaKios": "Toko1",
                "namaPemilik": "PemilikToko",
                "nomorHp": "085640998889",
                "alamatKios": "Jalan Sawo",
                "expiredDate": 1383152400000
            },
            "alamat": "Jalan Macan 3",
            "telp": "085640000003",
            "contact": "irwan"
        },
        "cabang": {
            "id": 1,
            "kios": {
                "id": 1,
                "email": "toko1@gmail.com",
                "namaKios": "Toko1",
                "namaPemilik": "PemilikToko",
                "nomorHp": "085640998889",
                "alamatKios": "Jalan Sawo",
                "expiredDate": 1383152400000
            },
            "namaCabang": "Pasar A",
            "alamatCabang": "jalan Pasar A",
            "active": "Y"
        },
        "tanggal": 1380560400000,
        "keterangan": ""
    },
    "success": true
}
```


### Get All Pembelian. ###
* URL : http://103.246.107.74:8080/sikios/pembelian
* Request Method : GET
* Content-Type : application/json
* Example Response :

```
#!json
[{
    "id": 1,
    "total": 2000000,
    "supplier": {
        "id": 2,
        "nama": "PT Sari Roti",
        "kios": {
            "id": 1,
            "email": "toko1@gmail.com",
            "namaKios": "Toko1",
            "namaPemilik": "PemilikToko",
            "nomorHp": "085640998889",
            "alamatKios": "Jalan Sawo",
            "expiredDate": 1383152400000
        },
        "alamat": "Jalan Macan 3",
        "telp": "085640000003",
        "contact": "irwan"
    },
    "cabang": {
        "id": 1,
        "kios": {
            "id": 1,
            "email": "toko1@gmail.com",
            "namaKios": "Toko1",
            "namaPemilik": "PemilikToko",
            "nomorHp": "085640998889",
            "alamatKios": "Jalan Sawo",
            "expiredDate": 1383152400000
        },
        "namaCabang": "Pasar A",
        "alamatCabang": "jalan Pasar A",
        "active": "Y"
    },
    "tanggal": 1380560400000,
    "keterangan": "",
    "detailPembelians": [{
        "id": 1,
        "hargaBeli": 2000,
        "stok": 50,
        "barang": {
            "id": 1,
            "nama": "Rinso",
            "supplier": {
                "id": 2,
                "nama": "PT Sari Roti",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 3",
                "telp": "085640000003",
                "contact": "irwan"
            },
            "hargaJual": 1500,
            "hargaBeli": 1000,
            "stok": 50
        }
    }, {
        "id": 2,
        "hargaBeli": 1000,
        "stok": 30,
        "barang": {
            "id": 2,
            "nama": "Krupuk",
            "supplier": {
                "id": 2,
                "nama": "PT Sari Roti",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 3",
                "telp": "085640000003",
                "contact": "irwan"
            },
            "hargaJual": 2500,
            "hargaBeli": 2000,
            "stok": 20
        }
    }],
    "hutangs": [{
        "id": 1,
        "supplier": {
            "id": 2,
            "nama": "PT Sari Roti",
            "kios": {
                "id": 1,
                "email": "toko1@gmail.com",
                "namaKios": "Toko1",
                "namaPemilik": "PemilikToko",
                "nomorHp": "085640998889",
                "alamatKios": "Jalan Sawo",
                "expiredDate": 1383152400000
            },
            "alamat": "Jalan Macan 3",
            "telp": "085640000003",
            "contact": "irwan"
        },
        "sisa": 300000,
        "jatuhTempo": 1388422800000
    }, {
        "id": 2,
        "supplier": {
            "id": 3,
            "nama": "PT Sari Raya",
            "kios": {
                "id": 1,
                "email": "toko1@gmail.com",
                "namaKios": "Toko1",
                "namaPemilik": "PemilikToko",
                "nomorHp": "085640998889",
                "alamatKios": "Jalan Sawo",
                "expiredDate": 1383152400000
            },
            "alamat": "Jalan Macan 2",
            "telp": "085640000001",
            "contact": "arwan"
        },
        "sisa": 500000,
        "jatuhTempo": 1383152400000
    }]
}]
```

### Count Pembelian. ###
* URL : http://103.246.107.74:8080/sikios/pembelian/count
* Request Method : GET
* Content-Type : application/json
* Example Response : 

```
#!json

1
```

## **Penjualan :** ##
### Save Penjualan ###
* URL : http://103.246.107.74:8080/sikios/penjualan
* Request Method : POST
* Content-Type : application/json
* Body :

```
#!json
{
    "total": 2,
    "piutangs": [{
       
        "nama": "minah",
        "jatuhTempo": 1382029200000
    }, {
       
        "nama": "minul",
        "jatuhTempo": 1381942800000
    }],
    "detailPenjualans": [{
      
        "hargaJual": 2000,
        "hargaBeli": 1000,
        "stok": 20,
        "barang": {
            "id": 1,
            "nama": "Rinso",
            "supplier": {
                "id": 2,
                "nama": "PT Sari Roti",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 3",
                "telp": "085640000003",
                "contact": "irwan"
            },
            "hargaJual": 1500,
            "hargaBeli": 1000,
            "stok": 50
        },
        "profit": 1000
    }, {
       
        "hargaJual": 2500,
        "hargaBeli": 2000,
        "stok": 10,
        "barang": {
            "id": 2,
            "nama": "Krupuk",
            "supplier": {
                "id": 2,
                "nama": "PT Sari Roti",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 3",
                "telp": "085640000003",
                "contact": "irwan"
            },
            "hargaJual": 2500,
            "hargaBeli": 2000,
            "stok": 20
        },
        "profit": 500
    }],
    "tanggal": 1380928574000,
    "keterangan": "odol",
    "karyawan": {
        "id": 1,
        "password": "suryan",
        "nomorHp": "085641223334",
        "active": "Y",
        "namaKaryawan": "Suryan",
        "cabang": {
            "id": 1,
            "kios": {
                "id": 1,
                "email": "toko1@gmail.com",
                "namaKios": "Toko1",
                "namaPemilik": "PemilikToko",
                "nomorHp": "085640998889",
                "alamatKios": "Jalan Sawo",
                "expiredDate": 1383152400000
            },
            "namaCabang": "Pasar A",
            "alamatCabang": "jalan Pasar A",
            "active": "Y"
        },
        "jabatan": "TUKANG_BERSIH"
    }
}
```

* Respose:

```
#!json
{
    "message": "Sukses Save Penjualan com.blung.sikios.domain.Penjualan@3e86feb9",
    "status": "oke",
    "data": {
        "id": 5,
        "total": 2,
        "piutangs": [{
            "id": 3,
            "nama": "minah",
            "jatuhTempo": 1382029200000
        }, {
            "id": 4,
            "nama": "minul",
            "jatuhTempo": 1381942800000
        }],
        "detailPenjualans": [{
            "id": 3,
            "hargaJual": 2000,
            "hargaBeli": 1000,
            "stok": 20,
            "barang": {
                "id": 1,
                "nama": "Rinso",
                "supplier": {
                    "id": 2,
                    "nama": "PT Sari Roti",
                    "kios": {
                        "id": 1,
                        "email": "toko1@gmail.com",
                        "namaKios": "Toko1",
                        "namaPemilik": "PemilikToko",
                        "nomorHp": "085640998889",
                        "alamatKios": "Jalan Sawo",
                        "expiredDate": 1383152400000
                    },
                    "alamat": "Jalan Macan 3",
                    "telp": "085640000003",
                    "contact": "irwan"
                },
                "hargaJual": 1500,
                "hargaBeli": 1000,
                "stok": 50
            },
            "profit": 1000
        }, {
            "id": 4,
            "hargaJual": 2500,
            "hargaBeli": 2000,
            "stok": 10,
            "barang": {
                "id": 2,
                "nama": "Krupuk",
                "supplier": {
                    "id": 2,
                    "nama": "PT Sari Roti",
                    "kios": {
                        "id": 1,
                        "email": "toko1@gmail.com",
                        "namaKios": "Toko1",
                        "namaPemilik": "PemilikToko",
                        "nomorHp": "085640998889",
                        "alamatKios": "Jalan Sawo",
                        "expiredDate": 1383152400000
                    },
                    "alamat": "Jalan Macan 3",
                    "telp": "085640000003",
                    "contact": "irwan"
                },
                "hargaJual": 2500,
                "hargaBeli": 2000,
                "stok": 20
            },
            "profit": 500
        }],
        "tanggal": 1380928574000,
        "keterangan": "odol",
        "karyawan": {
            "id": 1,
            "password": "suryan",
            "nomorHp": "085641223334",
            "active": "Y",
            "namaKaryawan": "Suryan",
            "cabang": {
                "id": 1,
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "namaCabang": "Pasar A",
                "alamatCabang": "jalan Pasar A",
                "active": "Y"
            },
            "jabatan": "TUKANG_BERSIH"
        }
    },
    "success": true
}
```


### Get All Penjualan. ###
* URL : http://103.246.107.74:8080/sikios/penjualan
* Request Method : GET
* Content-Type : application/json
* Example Response :

```
#!json
[{
    "id": 1,
    "total": 2,
    "piutangs": [{
        "id": 1,
        "nama": "minah",
        "jatuhTempo": 1382029200000
    }, {
        "id": 2,
        "nama": "minul",
        "jatuhTempo": 1381942800000
    }],
    "detailPenjualans": [{
        "id": 1,
        "hargaJual": 2000,
        "hargaBeli": 1000,
        "stok": 20,
        "barang": {
            "id": 1,
            "nama": "Rinso",
            "supplier": {
                "id": 2,
                "nama": "PT Sari Roti",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 3",
                "telp": "085640000003",
                "contact": "irwan"
            },
            "hargaJual": 1500,
            "hargaBeli": 1000,
            "stok": 50
        },
        "profit": 1000
    }, {
        "id": 2,
        "hargaJual": 2500,
        "hargaBeli": 2000,
        "stok": 10,
        "barang": {
            "id": 2,
            "nama": "Krupuk",
            "supplier": {
                "id": 2,
                "nama": "PT Sari Roti",
                "kios": {
                    "id": 1,
                    "email": "toko1@gmail.com",
                    "namaKios": "Toko1",
                    "namaPemilik": "PemilikToko",
                    "nomorHp": "085640998889",
                    "alamatKios": "Jalan Sawo",
                    "expiredDate": 1383152400000
                },
                "alamat": "Jalan Macan 3",
                "telp": "085640000003",
                "contact": "irwan"
            },
            "hargaJual": 2500,
            "hargaBeli": 2000,
            "stok": 20
        },
        "profit": 500
    }],
    "tanggal": 1380928574000,
    "keterangan": "odol",
    "karyawan": {
        "id": 1,
        "password": "suryan",
        "nomorHp": "085641223334",
        "active": "Y",
        "namaKaryawan": "Suryan",
        "cabang": {
            "id": 1,
            "kios": {
                "id": 1,
                "email": "toko1@gmail.com",
                "namaKios": "Toko1",
                "namaPemilik": "PemilikToko",
                "nomorHp": "085640998889",
                "alamatKios": "Jalan Sawo",
                "expiredDate": 1383152400000
            },
            "namaCabang": "Pasar A",
            "alamatCabang": "jalan Pasar A",
            "active": "Y"
        },
        "jabatan": "TUKANG_BERSIH"
    }
}]
```

### Count Penjualan. ###
* URL : http://103.246.107.74:8080/sikios/penjualan/count
* Request Method : GET
* Content-Type : application/json
* Example Response : 

```
#!json

1
```