# Introduction
PxStat may be adapted for any language, however the application itself is entirely language agnostic. All language specific data and functionality must be defined in language plugins, one for each language. Any new language plugin must conform entirely to the ILanguagePlugin interface.

## Creating a language plugin - what you need to know:
* Language plugins will only work for PxStat versions 5.5.0 onwards.
* Language plugins for version 5.5.0 must be written in .Net 4.7.2. Plugins for version 6.0.0 onwards must be written in .Net 6.
* The plugin must contain a public class that fully implements ILanguagePlugin.
* The plugin will be compiled as a DLL
* Once built and deployed, the DLL is kept in the Resources/Internationalisation/LanguagePlugins folder in the PxStat project
* The server.config must contain the path to the DLL along with some other data as outlined below.
* If you setup a new language in PxStat without having created and configured a language plugin, the application will still work, however all server messages will be in English and there will be only very basic search engine capability. In these cases you will be using the inbuilt GenericLanguagePlugin.
* It is recommended that you use the GenericLanguagePlugin as a template for creating additional plugins.



