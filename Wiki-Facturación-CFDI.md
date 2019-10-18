# Ejemplos de JSON para timbrar

## Catálogos del SAT
* RegimenFiscal
  * xls: http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI.xls
  * xsd: [http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd](http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd)
* UsoCFDI: 
  * xls: http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI.xls
  * xsd: [http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd](http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd)
* Impuesto: 
  * xls: http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI.xls
  * xsd: [http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd](http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd)
* ClaveProdServ: 
  * xls: http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI.xls
  * xsd: [http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd](http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd)
* ClaveUnidad: 
  * xls: http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI.xls
  * xsd: [http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd](http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd)
* TipoDeComprobante
  * xls: http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI.xls
  * xsd: [http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd](http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd)
* LugarExpedicion: 
  * xls: http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI.xls
  * xsd: [http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd](http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd)
* MetodoPago: 
  * xls: http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI.xls
  * xsd: [http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd](http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd)
* Moneda: 
  * xls: http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI.xls
  * xsd: [http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd](http://www.sat.gob.mx/sitio_internet/cfd/catalogos/catCFDI.xsd)


## Factura 3.3

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "601"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G03"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 500,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 80
                    }]
                }
            },
            "ClaveProdServ": "10217811",
            "Cantidad": "1",
            "ClaveUnidad": "E48",
            "Unidad": "E48",
            "Descripcion": "Geranio+vivo+maculatum",
            "ValorUnitario": "500",
            "Importe": "500.00"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 80
            }]
        },
        "TotalImpuestosTrasladados": 80
    },
    "Version": "3.3",
    "Folio": 9,
    "Fecha": "2019-09-05T12:30:12",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 500,
    "Moneda": "MXN",
    "Total": 580,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "Complemento": {}
}
```

## Nota de crédito

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "601"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G01"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 110,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 17.6
                    }]
                }
            },
            "ClaveProdServ": "01010101",
            "Cantidad": "1",
            "ClaveUnidad": "EA",
            "Unidad": "EA",
            "Descripcion": "No+existe+en+el+catálogo",
            "ValorUnitario": "110",
            "Importe": "110.00"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 17.6
            }]
        },
        "TotalImpuestosTrasladados": 17.6
    },
    "Version": "3.3",
    "Folio": 11,
    "Fecha": "2019-09-05T13:12:28",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 110,
    "Moneda": "MXN",
    "Total": 127.6,
    "TipoDeComprobante": "E",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "CfdiRelacionados": {
        "CfdiRelacionado": [{
            "UUID": "E355EFB7-E168-416E-9985-604B112B16E7"
        }],
        "TipoRelacion": "01"
    },
    "Complemento": {}
}
```

## Nota de cargo

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "601"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G01"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 110,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 17.6
                    }]
                }
            },
            "ClaveProdServ": "01010101",
            "Cantidad": "1",
            "ClaveUnidad": "EA",
            "Unidad": "EA",
            "Descripcion": "No+existe+en+el+catálogo",
            "ValorUnitario": "110",
            "Importe": "110.00"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 17.6
            }]
        },
        "TotalImpuestosTrasladados": 17.6
    },
    "Version": "3.3",
    "Folio": 11,
    "Fecha": "2019-09-05T13:12:28",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 110,
    "Moneda": "MXN",
    "Total": 127.6,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "CfdiRelacionados": {
        "CfdiRelacionado": [{
            "UUID": "E355EFB7-E168-416E-9985-604B112B16E7"
        }],
        "TipoRelacion": "01"
    },
    "Complemento": {}
}
```

## Comprobante de pago

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "628"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "P01"
    },
    "Conceptos": [{
        "ClaveProdServ": "84111506",
        "Cantidad": "1",
        "ClaveUnidad": "ACT",
        "Descripcion": "Pago",
        "ValorUnitario": "0",
        "Importe": "0"
    }],
    "Complemento": {
        "Pagos": {
            "Pago": {
                "DoctoRelacionado": [{
                    "IdDocumento": "6D59E6E6-F703-4603-91FB-EE549464869E",
                    "MonedaDR": "MXN",
                    "MetodoDePagoDR": "PPD",
                    "NumParcialidad": "1",
                    "ImpSaldoAnt": "1000",
                    "ImpSaldoInsoluto": "0",
                    "ImpPagado": "1000"
                }],
                "FechaPago": "20190906120000",
                "FormaDePagoP": "01",
                "MonedaP": "MXN",
                "Monto": "1000"
            },
            "Version": "1.0"
        }
    },
    "Version": "3.3",
    "Folio": "65",
    "Fecha": "2019-09-06T09:28:54",
    "Sello": "@",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": "0",
    "Moneda": "XXX",
    "Total": "0",
    "TipoDeComprobante": "P",
    "LugarExpedicion": "64612"
}
```

## Nómina

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "601"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000+XAXX010101000",
        "UsoCFDI": "P01"
    },
    "Conceptos": [{
        "ClaveProdServ": "84111505",
        "Cantidad": "1",
        "ClaveUnidad": "ACT",
        "Descripcion": "Pago+de+nómina",
        "ValorUnitario": 5000,
        "Importe": 5000
    }],
    "Complemento": {
        "Nomina": {
            "Emisor": {
                "RegistroPatronal": "Y3746522105"
            },
            "Receptor": {
                "Curp": "AEAN090101HCLPPM01",
                "NumEmpleado": "100",
                "FechaInicioRelLaboral": "2019-09-05",
                "TipoContrato": "01",
                "RiesgoPuesto": "1",
                "ClaveEntFed": "NLE",
                "SalarioBaseCotApor": "5000",
                "NumSeguridadSocial": "18159149576",
                "TipoRegimen": "02",
                "PeriodicidadPago": "05",
                "SalarioDiarioIntegrado": "6000",
                "Antigüedad": "P0W"
            },
            "Percepciones": {
                "Percepcion": [{
                    "TipoPercepcion": "001",
                    "Clave": "001",
                    "Concepto": "Sueldos,+Salarios++Rayas+y+Jornales",
                    "ImporteExento": "5000",
                    "ImporteGravado": 0
                }],
                "TotalExento": 5000,
                "TotalGravado": 0,
                "TotalSueldos": 5000
            },
            "Version": "1.2",
            "TipoNomina": "O",
            "FechaPago": "2019-09-05",
            "FechaInicialPago": "2019-08-05",
            "FechaFinalPago": "2019-09-05",
            "NumDiasPagados": "30",
            "TotalPercepciones": 5000
        }
    },
    "Version": "3.3",
    "Folio": "12",
    "Fecha": "2019-09-05T13:39:55",
    "Sello": "@",
    "FormaPago": "99",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 5000,
    "Moneda": "MXN",
    "Total": 5000,
    "TipoDeComprobante": "N",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "FechaPago": "2019-09-05"
}
```

## Addenda

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "628"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G03"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 100,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 16
                    }]
                }
            },
            "ClaveProdServ": "10213200",
            "Cantidad": "1",
            "ClaveUnidad": "H87",
            "Unidad": "H87",
            "Descripcion": "Clavel (dianthus) vivo",
            "ValorUnitario": "100",
            "Importe": "100.00"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 16
            }]
        },
        "TotalImpuestosTrasladados": 16
    },
    "Version": "3.3",
    "Folio": 60,
    "Fecha": "2019-09-06T09:17:38",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 100,
    "Moneda": "MXN",
    "Total": 116,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "Addenda": {
        "FondoGarantia": {
            "FondoGarantia": {
                "Importe": "5.8",
                "PeriodoEnMeses": "01",
                "Descripcion": "Retenci\u00f3n de Fondo de Garantia 5%"
            }
        }
    },
    "Complemento": [],
    "uuid": "5C0D8B3A-236A-4072-BFCB-312E506F45D1"
}
```

## Complementos

### Donatarias

```Javascript
{
  "Emisor": {
    "Rfc": "TCM970625MB1",
    "Nombre": "TCM970625MB1",
    "RegimenFiscal": "601"
  },
  "Receptor": {
    "Rfc": "XAXX010101000",
    "Nombre": "XAXX010101000",
    "UsoCFDI": "G01"
  },
  "Conceptos": {
    "Concepto": [
      {
        "Impuestos": {
          "Traslados": {
            "Traslado": [
              {
                "Base": 1,
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 0.16
              }
            ]
          }
        },
        "ClaveProdServ": "10151811",
        "Cantidad": "1",
        "ClaveUnidad": "H87",
        "Unidad": "H87",
        "Descripcion": "Semillas o plántulas de ginseng",
        "ValorUnitario": "1",
        "Importe": "1"
      }
    ]
  },
  "Impuestos": {
    "Traslados": {
      "Traslado": [
        {
          "Impuesto": "002",
          "TipoFactor": "Tasa",
          "TasaOCuota": 0.16,
          "Importe": 0.16
        }
      ]
    },
    "TotalImpuestosTrasladados": 0.16
  },
  "Version": "3.3",
  "Folio": 56,
  "Fecha": "2019-08-29T13:49:14",
  "Sello": "@",
  "FormaPago": "01",
  "NoCertificado": "20001000000300022762",
  "Certificado": "@",
  "SubTotal": 1,
  "Moneda": "MXN",
  "Total": 1.16,
  "TipoDeComprobante": "I",
  "MetodoPago": "PUE",
  "LugarExpedicion": "66050",
  "Complemento": {
    "Donatarias": {
      "version": "1.1",
      "fechaAutorizacion": "2019-08-29",
      "noAutorizacion": "123",
      "leyenda": "hola"
    }
  },
  "uuid": "D85D2353-9264-49DF-9DA2-AE0F0AE80420"
}
```

### Compraventa de divisas

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "628"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G03"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 100,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 16
                    }]
                }
            },
            "ClaveProdServ": "10213200",
            "Cantidad": "1",
            "ClaveUnidad": "H87",
            "Unidad": "H87",
            "Descripcion": "Clavel (dianthus) vivo",
            "ValorUnitario": "100",
            "Importe": "100"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 16
            }]
        },
        "TotalImpuestosTrasladados": 16
    },
    "Version": "3.3",
    "Folio": 37,
    "Fecha": "2019-09-02T12:40:30",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 100,
    "Moneda": "MXN",
    "Total": 116,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "Complemento": {
        "Divisas": {
            "version": "1.0",
            "tipoOperacion": "compra"
        }
    },
    "uuid": "0E663635-FB15-4DF5-9B7F-8E2E6E0301B4"
}
``` 

# Leyendas fiscales

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "628"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G03"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 100,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 16
                    }]
                }
            },
            "ClaveProdServ": "10213200",
            "Cantidad": "1",
            "ClaveUnidad": "H87",
            "Unidad": "H87",
            "Descripcion": "Clavel (dianthus) vivo",
            "ValorUnitario": "100",
            "Importe": "100"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 16
            }]
        },
        "TotalImpuestosTrasladados": 16
    },
    "Version": "3.3",
    "Folio": 38,
    "Fecha": "2019-09-03T10:09:18",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 100,
    "Moneda": "MXN",
    "Total": 116,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "Complemento": {
        "LeyendasFiscales": {
            "version": "1.0",
            "Leyenda": [{
                "textoLeyenda": "TEXTOOOOOOOOO"
            }]
        }
    },
    "uuid": "59FED6D2-E892-4447-A985-051BF91991C3"
}
```

### Personas físicas integrantes de coordinados

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "628"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G03"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 100,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 16
                    }]
                }
            },
            "ClaveProdServ": "10213200",
            "Cantidad": "1",
            "ClaveUnidad": "H87",
            "Unidad": "H87",
            "Descripcion": "Clavel (dianthus) vivo",
            "ValorUnitario": "100",
            "Importe": "100"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 16
            }]
        },
        "TotalImpuestosTrasladados": 16
    },
    "Version": "3.3",
    "Folio": 42,
    "Fecha": "2019-09-03T11:26:02",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 100,
    "Moneda": "MXN",
    "Total": 116,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "Complemento": {
        "PFintegranteCoordinado": {
            "version": "1.0",
            "ClaveVehicular": "1234",
            "Placa": "1234",
            "RFCPF": "RFC101010R10"
        }
    },
    "uuid": "74B11E15-ED2E-4F81-B166-4CDDFC7802E3"
}
```

### Turista pasajero extranjero 

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "612"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G01"
    },
    "Conceptos": {
        "Concepto": [
            {
                "Impuestos": {
                    "Traslados": {
                        "Traslado": [
                            {
                                "Base": 1,
                                "Impuesto": "002",
                                "TipoFactor": "Tasa",
                                "TasaOCuota": 0.16,
                                "Importe": 0.16
                            }
                        ]
                    }
                },
                "ClaveProdServ": "10151811",
                "Cantidad": "1",
                "ClaveUnidad": "H87",
                "Unidad": "H87",
                "Descripcion": "Semillas o plántulas de ginseng",
                "ValorUnitario": "1",
                "Importe": "1"
            }
        ]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [
                {
                    "Impuesto": "002",
                    "TipoFactor": "Tasa",
                    "TasaOCuota": 0.16,
                    "Importe": 0.16
                }
            ]
        },
        "TotalImpuestosTrasladados": 0.16
    },
    "Version": "3.3",
    "Folio": 58,
    "Fecha": "2019-09-03T13:28:11",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "00001000000408498931",
    "Certificado": "@",
    "SubTotal": 1,
    "Moneda": "MXN",
    "Total": 1.16,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "66050",
    "Complemento": {
        "TuristaPasajeroExtranjero": {
            "version": "1.0",
            "fechadeTransito": "2019-09-03T07:30:00",
            "tipoTransito": "Salida",
            "datosTransito": {
                "Via": "Aérea",
                "TipoId": "1212",
                "NumeroId": "233",
                "Nacionalidad": "MX",
                "EmpresaTransporte": "aero MX"
            }
        }
    },
    "uuid": "63AD85F0-7E41-485C-980F-F17AFC85EBEF"
}
```

### CFDI Registro Fiscal

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "628"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G03"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 100,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 16
                    }]
                }
            },
            "ClaveProdServ": "10213200",
            "Cantidad": "1",
            "ClaveUnidad": "H87",
            "Unidad": "H87",
            "Descripcion": "Clavel (dianthus) vivo",
            "ValorUnitario": "100",
            "Importe": "100"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 16
            }]
        },
        "TotalImpuestosTrasladados": 16
    },
    "Version": "3.3",
    "Folio": 45,
    "Fecha": "2019-09-04T11:20:17",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 100,
    "Moneda": "MXN",
    "Total": 116,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "Complemento": {
        "CFDIRegistroFiscal": {
            "Version": "1.0",
            "Folio": "1234567890123456"
        }
    },
    "uuid": "D8FD20F4-F72B-4854-9B62-63C0E478CC48"
}
```

### Pago en especie

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "628"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G03"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 100,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 16
                    }]
                }
            },
            "ClaveProdServ": "10213200",
            "Cantidad": "1",
            "ClaveUnidad": "H87",
            "Unidad": "H87",
            "Descripcion": "Clavel (dianthus) vivo",
            "ValorUnitario": "100",
            "Importe": "100"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 16
            }]
        },
        "TotalImpuestosTrasladados": 16
    },
    "Version": "3.3",
    "Folio": 44,
    "Fecha": "2019-09-04T10:21:37",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 100,
    "Moneda": "MXN",
    "Total": 116,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "Complemento": {
        "PagoEnEspecie": {
            "Version": "1.0",
            "CvePIC": "AAA111939AAA-20111212-123",
            "FolioSolDon": "PE-12-12345",
            "PzaArtNombre": "nombresin",
            "PzaArtTecn": "lol",
            "PzaArtAProd": "1994",
            "PzaArtDim": "190"
        }
    },
    "uuid": "7EE06B2C-CF0F-429B-B119-7B84F0772AFE"
}
``` 

### Aerolineas

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "628"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G03"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 100,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 16
                    }]
                }
            },
            "ClaveProdServ": "10213200",
            "Cantidad": "1",
            "ClaveUnidad": "H87",
            "Unidad": "H87",
            "Descripcion": "Clavel (dianthus) vivo",
            "ValorUnitario": "100",
            "Importe": "100"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 16
            }]
        },
        "TotalImpuestosTrasladados": 16
    },
    "Version": "3.3",
    "Folio": 48,
    "Fecha": "2019-09-05T12:05:47",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 100,
    "Moneda": "MXN",
    "Total": 116,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "Complemento": {
        "Aerolineas": {
            "Version": "1.0",
            "TUA": "1234",
            "OtrosCargos": {
                "Cargo": [{
                    "CodigoCargo": "1234",
                    "Importe": "100"
                }, {
                    "CodigoCargo": "123",
                    "Importe": "12.12"
                }],
                "TotalCargos": "112.12"
            }
        }
    },
    "uuid": "43D81447-54CF-4AB2-9039-411C31D65AA8"
}
```

### Vehículos usados

```Javascript
{
    "Emisor": {
        "Rfc": "TCM970625MB1",
        "Nombre": "TCM970625MB1",
        "RegimenFiscal": "628"
    },
    "Receptor": {
        "Rfc": "XAXX010101000",
        "Nombre": "XAXX010101000",
        "UsoCFDI": "G03"
    },
    "Conceptos": {
        "Concepto": [{
            "Impuestos": {
                "Traslados": {
                    "Traslado": [{
                        "Base": 100,
                        "Impuesto": "002",
                        "TipoFactor": "Tasa",
                        "TasaOCuota": 0.16,
                        "Importe": 16
                    }]
                }
            },
            "ClaveProdServ": "10213200",
            "Cantidad": "1",
            "ClaveUnidad": "H87",
            "Unidad": "H87",
            "Descripcion": "Clavel (dianthus) vivo",
            "ValorUnitario": "100",
            "Importe": "100"
        }]
    },
    "Impuestos": {
        "Traslados": {
            "Traslado": [{
                "Impuesto": "002",
                "TipoFactor": "Tasa",
                "TasaOCuota": 0.16,
                "Importe": 16
            }]
        },
        "TotalImpuestosTrasladados": 16
    },
    "Version": "3.3",
    "Folio": 36,
    "Fecha": "2019-09-02T10:15:48",
    "Sello": "@",
    "FormaPago": "01",
    "NoCertificado": "20001000000300022762",
    "Certificado": "@",
    "SubTotal": 100,
    "Moneda": "MXN",
    "Total": 116,
    "TipoDeComprobante": "I",
    "MetodoPago": "PUE",
    "LugarExpedicion": "64612",
    "Complemento": {
        "VehiculoUsado": {
            "InformacionAduanera": [{
                "numero": "1234",
                "fecha": "2019-09-01"
            }],
            "Version": "1.0",
            "montoAdquisicion": "100",
            "montoEnajenacion": "100",
            "claveVehicular": "1234",
            "marca": "Rari",
            "tipo": "Sport",
            "modelo": "1990",
            "valor": "100"
        }
    },
    "uuid": "0C3AF455-98B7-4CAB-BC70-23F8B5212DFA"
}
```