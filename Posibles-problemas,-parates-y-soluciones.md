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

> * Chequear que versiones de php se tienen instaladas, para determinar cual se debe habilitar o deshabilitar : _ls /etc/apache2/mods-enabled_
> * Deshabilitar el modulo que no se va usar, en mi caso php5 : _a2dismod php5_
> * Reiniciar el servidor : _/etc/init.d/apache2 restart_

### Problemas con la DB y mapeo
Al crear las entidades tener cuidado con los nombres que se le asignan, debido a que estos pasan a miniscula cuando tienen que ser pasados a tabla en Postgre, asi que lo mjor es asinar nombresen minisculas.