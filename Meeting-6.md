**Time:** 11:30AM - 12:00PM (30 minutes)

**Date:** 4 November 2024

**Attendants:** Atip Kajitamkul, Wim Vanderbauwhede

**Progress made in the week:**

* Continue on streamline CI-CD 
** Dug into the rdp (remote debugging procol) of web browser which used in web-ext that include method for install the temporary plugin, however seem to not have the method for requesting the uuid (only have request for general info of plugin .
```
{
  actor: 'server1.conn0.webExtensionDescriptor14',
  debuggable: true,
  hidden: false,
  iconURL: 'file:///FullPath-EnergyEmissions-Cost-Model/beastify/icons/beasts-48.png',
  id: 'test@temporary-addon',
  isSystem: false,
  isWebExtension: true,
  manifestURL: 'moz-extension://322f0b36-d028-4e4a-b163-c7e22474f8a8/manifest.json',
  name: 'Beastify',
  persistentBackgroundScript: true,
  temporarilyInstalled: true,
  traits: { supportsReloadDescriptor: true, watcher: true },
  url: 'file:///FullPath-EnergyEmissions-Cost-Model/beastify/',
  warnings: []
}
```