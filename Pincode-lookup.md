The **pincode lookup** allows to only enter the pincode of an address and resolve the city from it.

## Preparation 
Open **Pincode List**, then **Menu > Import Pincodes**. Select a file with pincodes, ERPNextSwiss contains a recent set which is available from _/assets/erpnextswiss/res/pincodes.csv_. Click import and all new pincodes will be loaded. The csv importer expects a UTF-8 encoded file with the column definition in the first row. The column sequence does not matter, but should contain the columns _pincode, city, canton, canton_code, country and country_code_.

For the forms, where the lookup should take place, include a custom script like

    frappe.ui.form.on("Address", {
        pincode: function(frm) {
            if (frm.doc.pincode) {
	        get_city_from_pincode(frm.doc.pincode, 'city');
            }
        }
    });

## Usage
Enter a pincode and hit tab. The lookup will try to find the code. If it finds it, it will fetch the city to the target field. If there are multiple matches, there is a select dialog to choose.