## Definition
Bundles are PHP packages that have a symfony recipe attached to them.

## Notes
Not all composer libraries are installed as bundles
FrameworkBundle add packages as service. For example: `HttpClientInterface` from `symfony\http-client` even if no recipe was attached to the package

## Instantiating bundle configuration 
A bundle configuration can be changed in `config/packages/<packagename>.yaml`

### To see default values of a bundle configuration:
Example: `bin/console debug:config twig`

### To see all the possible configuation of a bundle:
Example: `bin/console config:dump twig`

### Important info
All the configuration keys and entries can be moved to a single yaml file.

