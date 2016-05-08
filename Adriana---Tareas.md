Definiciones Adriana.

1. Agregar a la actualizacion de estado de Provider y Furniture los campos de usuario y fecha de modificacion.
* En el furniture en el showAndEdit agregar el tax_rate, mostrar y editar. Mirar como se obtiene los datos en el crear de Furniture
* En el index agregar como columna el tax_rate y que se pueda realizar la busqueda por este campo en furniture.
* En la vista de busqueda de mobiliarios(dialog) agregar filtro por tasa de impuesto(tax_rate).



purchase_invoice
* fiscalStampNumber
* Number
* exemptTotal
* vat05total
* vat10total
* vatted05total
* vatted10total
* vatTotal
* amountTotal
* providerCode
* providerDescription

purchase_invoice_detail
* code
* description
* price
* taxRate
* vat05
* vat10
* amount