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
**_SOLUCION: Deshabilitar el modulo de la version que no se desea usar _**

> 