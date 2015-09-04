## **About**

This page helps you to set up the Mezuro plugin on colab. For that, you should have colab installed. You can find information of how to do it [here](https://github.com/colab/colab).

***

## **Plugin Configuration**

On your virtual machine running colab, follow these steps:

1. Use the colab environment to install the plugin.
   ```bash
      workon colab
      pip install colab_mezuro
   ```

2. Create a directory for colab plugins.

   ```bash
      cd /etc/colab
      mkdir plugins.d
   ```

3. The environment variable `RAILS_RELATIVE_URL_ROOT` has to be set. It will be used when running Mezuro. For example:
  ```RAILS_RELATIVE_URL_ROOT=/mezuro rails s -b 0.0.0.0```

4. Create the file `mezuro.py`. Set the ```upstream``` with the information of the machine running `Prezento`, ```processor_address``` with the information of the machine running `KalibroProcessor`, ```configurations_address``` with the information of the machine running `KalibroConfigurations` and put it inside the ```plugins.d``` directory. Finally, replace the `prefix` with the corresponding value of the `RAILS_RELATIVE_URL_ROOT` variable. Notice that the `^` is important. Don't erase it!

```python
from django.utils.translation import ugettext_lazy as _
from colab.plugins.utils.menu import colab_url_factory

name = 'colab_mezuro'
verbose_name = 'Mezuro Plugin'

# Replace it with the information of the machine running Mezuro
upstream = 'http://localhost:3000/mezuro/'
# Replace it with the information of the machine running KalibroProcessor and KalibroConfigurations respectively  
extra = {'processor_address': 'http://localhost:8082', 'configurations_address': 'http://localhost:8083'}
#middlewares = []

urls = {
    'include': 'colab_mezuro.urls',
    'namespace': 'mezuro',
    'prefix': '^mezuro/', # Replace it with the value of the variable RAILS_RELATIVE_URL_ROOT
}

menu_title = _('Code Quality')

url = colab_url_factory('mezuro')

menu_urls = (
    url(display=_('Projects'), viewname='mezuro',
        kwargs={'path': 'projects'}, auth=False),
    url(display=_('Repositories'), viewname='mezuro',
        kwargs={'path': 'repositories'}, auth=False),
    url(display=_('Configurations'), viewname='mezuro',
        kwargs={'path': 'kalibro_configurations'}, auth=False),
    url(display=_('Reading Groups'), viewname='mezuro',
        kwargs={'path': 'reading_groups'}, auth=False),
)
```
The last step is to run the colab server.

```bash
   colab-admin runserver 0.0.0.0:8000
```

And don't forget that, when running prezento, you must add a prefix to define the relative URL.

```RAILS_RELATIVE_URL_ROOT=/mezuro rails s -b 0.0.0.0```