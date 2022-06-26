# Welcome to the moodle-filter_wavefront wiki!
filter_wavefront is a Moodle plugin that allows content creators to easily include 3D models from a mod_wavefront gallery anywhere in Moodle that supports filtering. Please note this plugin requires version 2022061104 (release 0.0.2.0) or above of the mod_wavefront activity - see <a href="https://github.com/iandavidwild/moodle-mod_wavefront">https://github.com/iandavidwild/moodle-mod_wavefront</a>.

The mod_wavefront and filter_wavefront plugins work together as follows:
* mod_wavefront generates unique shortcodes for each 3D model displayed in a gallery.
* filter_wavefront replaces a short code with the associated 3D model.

## Moodle
Moodle is a virtual learning environment (VLE) or course management system (CMS) - a free open source software package designed to help educators create effective online courses based on sound pedagogical principles. You can read more about Moodle by visiting <a href="https://moodle.org">https://moodle.org</a>

# Installing the plugin
This module can be installed as a ZIP file from the _Install plugins_ page. There are no additional steps required.

Note: if you want to install the plugin as a ZIP file, Moodle expects a single folder in the root named _wavefront_ (i.e. not the repo name moodle-mod_wavefront). If you want to download the source to a Moodle server you should copy it to /path/to/moodle/filter/wavefront.

## Dependences
filter_wavefront depends on mod_wavefront version 2022061104 (release 0.0.2.0) or above. Please visit <a href="https://github.com/iandavidwild/moodle-mod_wavefront">https://github.com/iandavidwild/moodle-mod_wavefront</a> for details. You will need to be viewing 3D models on a device capabable of running [WebGL](https://en.wikipedia.org/wiki/WebGL). WebGL is widely supported by modern browsers. However its availability can be dependent on other factors like the GPU supporting it.

# Site administration settings
The Wavefront filter can be enabled from Administration > Site administration > Plugins > Filters > Manage filters.

The Wavefront filter works without any additional configuration.

# Embed shortcodes
These codes can be used to insert 3D models elsewhere in Moodle. 

## Obtaining a code
Before you begin, ensure the Wavefront filter is installed and enabled. You will need to install the Wavefront renderer activity plugin, create a gallery, and upload one or more models to that gallery. For full instructions on configuring a gallery and uploading models see [https://github.com/iandavidwild/moodle-mod_wavefront/wiki#wavefront-activity-settings](https://github.com/iandavidwild/moodle-mod_wavefront/wiki#wavefront-activity-settings). 

To obtain a code, ensure gallery editing is turned on and that your role has the _mod/wavefront:embed_ capability:

![Screen grab showing a wavefront model shortcode](https://ianwild.co.uk/wp-content/uploads/2022/06/shortcode.jpg)

_**Note:** shortcodes will not be displayed unless the Wavefront filter is installed and enabled._ 

## Using a code
Simply insert a code wherever you wish to display a model. For example, the above model of a human skeleton is being included on a Moodle page:

![Screen grab showing how a shortcode can be used in a Moodle Page](https://ianwild.co.uk/wp-content/uploads/2022/06/using_embed_code.jpg)

Once rendered, the model is displayed:

![Screen grab showing a shortcode being used to display a model of the human skeleton](https://ianwild.co.uk/wp-content/uploads/2022/06/emded_example.jpg)

## Augmented reality (AR)
If, over in the Wavefront gallery, the model has _Enable AR view_ set to _Yes_ then a **View in AR** button is displayed beneath the embedded model. The model can then be viewed in augmented reality on devices that support it. See [https://github.com/iandavidwild/moodle-mod_wavefront/wiki#a-note-on-augmented-reality-support](https://github.com/iandavidwild/moodle-mod_wavefront/wiki#a-note-on-augmented-reality-support)

# Troubleshooting
If an embed code is not working then:
* has the model been deleted? Check that the model is still available.
* has the Atto editor formatted the code with additional, hidden HTML? Try deleting the embed code and re-inserting it. If you are familiar with HTML then try switching to _HTML/Code view_ and ensure the embed code is unaltered. See [https://docs.moodle.org/400/en/Atto_editor#Atto_editor_toolbar](https://docs.moodle.org/400/en/Atto_editor#Atto_editor_toolbar)