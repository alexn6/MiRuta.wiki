## Infraestructura: instalacion de ambiente de desarrollo

### Instalacion de phppgadmin
Al instalar phppgadmin se instala una version de php5, considerar que esta puede entrar en conflicto con otras versiones de php distintas. Si se cuenta con mas de una version de php controlar que solo uno de los modulos este en la configuracion.

> * Restarting Apache httpd web server apache2                                    [fail] 
> * The apache2 configtest failed. 
  Output of config test was: 
  Segmentation fault (core dumped) 
  Action 'configtest' failed.
  The Apache error log may have more information.

Seria el mensaje de error que surge por este conflicto de versiones.

**SOLUCION:** _deshabilitar el modulo de la version que no se desea usar_

> * Check how many php you have installed and which one is required/enabled in your apache by locating directory : _ls /etc/apache2/mods-enabled_
> * Disable php module which is not required.In my case it was php5(I have to use php7.1 instead of php5), so type : _a2dismod php5_
> * Then restart your apache server : _/etc/init.d/apache2 restart_

