Welcome to the C_ARM_NXP-LPC4337 wiki!
/*
 * Date: 2019-02-13
 * ing. Cesar Cruz
 * Código desarrollado haciendo uso de la libreria Sapi
 * desarrollo en baremetal de una maquina de estados para un antirebote y cambio de estado de LED
 * implementado en un ARM Cortex M4 de NXP LPC4337, placa eduCIAA
 */

Este es un ejemplo básico que desarrollé en un entorno de programación eclipse OXYGEN para ARM con el compilador GCC, la tarjeta cuenta con puertos GPIO los cuales se usaron para controlar los LEDS y Botones. La librería SAPI es un desarrollo Esp. Ing. Eric Pernia-FIUBA, como parte de su maestría en sistemas embebidos

 <a data-flickr-embed="true"  href="https://www.flickr.com/photos/159726021@N04/47210823781/in/dateposted-public/" title="Educiaa"><img src="https://farm8.staticflickr.com/7850/47210823781_ce786b5cd8_z.jpg" width="640" height="458" alt="Educiaa"></a>

Los estados que se plantearon fueron los siguientes:

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/159726021@N04/33344511608/in/dateposted-public/" title="señal_rebote"><img src="https://farm8.staticflickr.com/7826/33344511608_7fa34cdeb9_z.jpg" width="640" height="335" alt="señal_rebote"></a>

Donde los tiempos estimados, fueron tomados de referencia de otros experimientos, donde se estima un tiempo de 40ms para FALLING and RASING 


<a data-flickr-embed="true"  href="https://www.flickr.com/photos/159726021@N04/33344510188/in/dateposted-public/" title="maquina_st"><img src="https://farm8.staticflickr.com/7882/33344510188_8085338f30_z.jpg" width="640" height="357" alt="maquina_st"></a>

En base a los estados identificados, se plantea una maquina de estados tipo Meely