
## Logic

* For every purchase record inserted, perform inventory update:

  Product->received_inv =   Product->received_inv   +   Purchase->purchase_qty


* For every order record inserted, perform inventory update:

   Product->sold_inv =   Product->sold_inv  +   Order->order_qty
   For every purchase & order inserted above, perform inventory update:

   Product->onhand_inv = (Product->start_inv + Product->received_inv) –  Product->sold_inv


•	For End of Day:   

Copy Product inventory information into Product History table

	Update Product inventory information.

		Product->start_inv = Product->onhand_inv
		Product->received_inv = 0
		Product->sold_inv = 0

		Above update in preparation for next business date.   

