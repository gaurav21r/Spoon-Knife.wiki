### We are updating partially all files and databases. 
1. Firstly, update the joomla core.
1. then, update external plugins which we are using in the package. (e.g.) - SP Page Builder Pro 
1. update the `sellacious core package` and after installing it stop the progress loading bar. and also update `pkg_sellacious_extended`
1. Finally, need to test all new and existing frontend and backend functionality. If every thing goes fine. Then we add database files in the installation folder after separating sample data and core joomla database as below. 

> NOTE: export custom settings: uncheck auto increment, Checkbox tick create table if not exist

<details>
<summary>How to update "joomla.sql"</summary>

> Export Database - 'joomla.sql' with all structure and core data.
Replace	table prefix to #__

1. Remove	__session
1. Remove value	__schemas (ONLY delete the value with 700 ID.)
1. Remove	__sellacious_utm
1. Remove	__sellacious_utm_links
1. Remove	__sellacious_cart
1. Empty	__sellacious_cart_info
1. Remove	__sellacious_mailqueue
1. Remove	__sellacious_profiles (remove ONLY super admin id row)
1. Remove	__sellacious_sellers ()
1. Replace	__sellacious_config
1. Remove	__users
1. Remove	__user_usergroup_map
</details>
<details>

<summary>How to update "sample_sellacious.sql"</summary>

> Export Database - 'joomla.sql' with all structure and core data.
Replace	table prefix to #__

1. #__sellacious_categories
1. #__sellacious_clients
1. #__sellacious_fields
1. #__sellacious_field_values
1. #__sellacious_manufacturers
1. #__sellacious_media
1. #__sellacious_physical_sellers
1. #__sellacious_products
1. #__sellacious_product_categories
1. #__sellacious_product_physical
1. #__sellacious_product_physical

1. #__sellacious_product_physical


1. Remove	__sellacious_utm
1. Remove	__sellacious_utm_links
1. Remove	__sellacious_cart
1. Empty	__sellacious_cart_info
1. Remove	__sellacious_mailqueue
1. Remove	__sellacious_profiles (remove ONLY super admin id row)
1. Remove	__sellacious_sellers ()
1. Replace	__sellacious_config
1. Remove	__users
1. Remove	__user_usergroup_map
</details>