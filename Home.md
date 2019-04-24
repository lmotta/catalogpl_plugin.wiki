<img src="https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/planet.svg" width="80" height="80"/>

# Catalog Planet Labs Plugin  

***Catalog Planet Labs*** makes it easy to add images from Planet Labs API. This plugin, a panel window, lets you get images from the Planet Labs API(Version 1), by performing searches for images that intersect with the extent of the map window.  

## Steps: ##  

* **The API Key:**  
When run the first time the plugin, will need enter the Key.
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/key_enter.png "Key enter")  
If you want save yours key, mark 'Register', so, the next time, you won't need type again.  
After the key has been typed or registered, you can copy this to clipboard or clean its the register.  
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/key_clipboard_clean.png "Key clipboard or clean")  
Yours key define the type of license for using images(download and tiles service).

* ***Search images***  
First, you need have a layer in view. Next you go to a region where you want the images.  
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/planet_place.png "Planet")
Select the image type(Planet, Rapideye or Skysat) and, the range of dates.  
The Search will made using the extent of view and the range of dates. The result will be a ***catalog layer***.  
***Catalog layer*** is a temporary vector layer with footprint of images and their metadata.   
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/catalog_layer.png "Catalog layer")
The catalog layer has a custom form and actions.
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/custom_form.png "Custom form")   
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/menu_feature.png "Menu feature")
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/menu_layer.png "Menu layer")  

* ***Add images***  
You can add XYZ tiles or TIF files. If catalog layer have some features(images) selected, only the images of features selected will go added, otherwise, all images of catalog layer will go added.  
For download TIF images, the image need be active in Planet server(status). Only analytic images will be download.  
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/status_image.png "Image status")  
    * See metadata if your image is active for download. You can use the expression for select, you can do a double click in status item(Key), and, the expression will be created and send to clipboard. If you make a double click in value of status, the value will go to clipboard.  
    Example:  
    map_get( map_get( map_get( json_to_map( "meta_json" ), 'assets_status' ), 'a_analytic' ), 'status' ) = 'active'
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/expression.png "Expression")  
    * When you are downloading, the status of images are updated, if the value is inactive, the download will request to activate. 
    * If have images with status different of 'active', will be show a message with the theirs total.  

    The monthly mosaic images can only be added how XYZ tiles.  
![alt-text-1](https://github.com/lmotta/catalogpl_plugin/blob/qgis3/doc/monthly_mosaics.png "Monthly mosaic")


## Considerations: ##  

* It is a product from Planet Explorers program (https://www.planet.com/explorers/), it is not an official Planet Labs's plugin.
