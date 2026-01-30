
**Documentación de la estructura:** https://learn.microsoft.com/es-es/windows/win32/api/winuser/ns-winuser-kbdllhookstruct

**Objetivo de la estructura:** 

Estructura de datos que Windows utiliza para proporcionar información detallada sobre un evento de teclado interceptado a bajo nivel.
Esta estructura contiene datos como la tecla involucrada, su código de exploración y el estado del evento, permitiendo al programa conocer las características del evento de teclado que ocurrió.

Contiene información detallada del evento de teclado; algunos de sus campos son los siguientes:

- vkCode: Un código de clave virtual es un valor numérico definido por el sistema operativo que identifica una tecla específica del teclado, independientemente del carácter que produzca o de la distribución del teclado utilizada, el código debe ser un valor del intervalo de 1 a 254. <br>

A pesar de encontrarse en el último nivel de la jerarquía de procesamiento de teclas, puede identificarse fácilmente mediante las constantes simbólicas definidas por el sistema.

¿A qué me refiero con esto? Podemos ver el siguiente ejemplo:

```
# Primero declaramos el vkCode devuelto por la estructura.
DWORD vk_code = pKeyboard->vkCode;

# Definimos una igualación en la cual el sistema sabe qué tecla estamos buscando.
if(vk == VK_SPACE){
    std::cout << "Tecla [SPACE] presionada" << std::endl;
}
```

**Información a considerar:**
Los valores de un código virtual pueden cambiar en algunos dispositivos pero el sistema aun así puede saber qué tecla fue presionada mediante una igualación

- scanCode: Cuando se presiona una tecla, el teclado envía primero un scan code al controlador del teclado.
Este código es generado por el hardware y representa la tecla física que fue presionada o liberada, antes de que el sistema operativo lo traduzca a niveles superiores como un código virtual <br>

**Información a considerar:**
Los valores de un scan code pueden cambiar en algunos dispositivos.

- flags: Contiene banderas que describen cómo ocurrió el evento con el operador AND bit a bit "&" <br>

En la documentación oficial puede resultar algo complejo entender las banderas, pero intentaré explicarlas de la mejor manera:

- LLKHF_EXTENDED: Una tecla extendida es aquella que agrega más funcionalidades a una tecla estándar o clásica.

Te daré un ejemplo: si has tenido en algún momento, o tienes, una laptop, observa que las teclas F1 a F12 incluyen símbolos adicionales, como un signo de interrogación (?) o una estrella similar a un asterisco (*), que representan funciones como subir o bajar el volumen.
Estas funcionalidades corresponden a teclas extendidas, ya que actúan de forma diferente al comportamiento clásico de las teclas de función. Al presionar F1 o F2, no solo se envía la función estándar, sino que también se activan funcionalidades extra asociadas a esa misma tecla.

Los códigos virtuales (vk_code) son una forma de poder saber si una tecla es extendida o no:

```c++
# 1 - Entra a cualquier video de youtube

# 2 - presiona la tecla para subir el volumen en tu laptop en mi caso es f3 asi que trabajare con dicha tecla

[f3] -> codigo virtual = 255 -> sube el volumen

podras observar que la tecla acvtiva la bandera LLKHF_EXTENDED

# 3 - ahora desactivaremos la funcionalidad extra para subir el volumen con la tecla fn presionando fn + f3 regresando a su funcionalidad de tecla clasica f3 y 
puedes observar que ya no se activa la bandera LLKHF_EXTENDED pero genera un codigo virtual diferente

[fn] + [f3] -> codigo virtual = 114 -> activa el filtrado de palabras

# 4 - Una de las formas para saber tambien cual es la tecla de funcion clasica puedes declarar un condicional de la siguiente manera 

if( vkCode == VK_F3 ) {
  std::cout << "Tecla F3 presionada" << std::endl;
}

implementando esto en el codigo puedes observar que el condicional muestra el mensaje de "Tecla F3 presionada" PERO no genera la bandera LLKHF_EXTENDED
```

- LLKHF_INJECTED: Indica si la tecla fue inyectada desde cualquier otro proceso.

Un ejemplo es una de las mejores herrmaientas para poder cambiar la funcionalidad de una tecla A y que su salida sea una tecla B es Microsoft powerToys si tu mismo haces una prueba 
y instalas dicho programa, cambias la salida de una tecla y la presionas arrojara la bandera LLKHF_INJECTED

o bien puedes hacer uso de las funciones.... <termianr esto>

- LLKHF_LOWER_IL_INJECTED: Indica si la tecla fue inyectada por software desde cualquier otro proceso con menos privilegios

- LLKHF_ALTDOWN: indica si la tecla alt fue presionada no importa si es sola o en combinacion con otra 

```c++
    if (flags & LLKHF_ALTDOWN)
    {
        // mensaje de tecla alt presionada
    }
```
- LLKHF_UP: Indica únicamente si la tecla fue liberada, pero puedes usar el operador ! para expresar lo contrario, obteniendo como resultado la tecla presionada. 
Esto es útil si deseas mantener un enfoque general sobre todas las teclas.

```c++
if (!(flags & LLKHF_UP)) // flag - tecla presionada
{
}

if (flags & LLKHF_UP) // flag - tecla liberada
{
}
```

- time: son los milisegundos que han pasado desde que iniciaste tu sistema operativo al momento de presionar y liberar una tecla.

Uno de los usos que podemos darle al miembro time puede ser saber el tiempo que fue presionada una tecla:

fórmula para calcular el tiempo total de la tecla presionada

```
Tiempo total de tecla presionada = time de tecla liberada − time de tecla presionada
```

Obtenemos el puntero a la estructura

```c++
KBDLLHOOKSTRUCT* pKeyboard = reinterpret_cast<KBDLLHOOKSTRUCT*>(lParam);
```

Definimos el miembro time devuelto por la estructura

```c++
DWORD time = pKeyboard->time;
```

Definimos un arreglo donde el vkCode de la tecla presionada se utiliza como índice.
- Cada posición del arreglo representa una tecla distinta (por ejemplo, vkCode = 22 → keyDownTime[22]).

```
DWORD keyDownTime[256];
```

Al presionar una tecla 
- Se verifica si en la posición del arreglo correspondiente al vkCode ya existe un valor almacenado.
Lo cual nos permite:
Evitar sobrescribir el tiempo si la tecla sigue presionada.
- Evitar sobrescribir el time si la tecla sigue presionada, ya que cuando dejas una tecla presionada el bucle de WM_KEYDOWN se repite indefinidamente con la misma posición en el array hasta que es liberada. De esta forma, solo almacenamos el valor al momento de pulsar; de lo contrario, estaríamos almacenando múltiples veces la misma tecla en el array, dándonos como resultado 0 al final, y no queremos eso.
- Confirmar que la posición de la tecla en el array fue limpiada correctamente cuando se liberó.

```c++
if (keyDownTime[vk] == 0)
```

Si la posición está vacía, se almacena el valor de time.
- Esto guarda el momento exacto en que la tecla fue presionada.

```c++
keyDownTime[vk] = time;
```

Al liberar una tecla 

Verificamos que exista un valor previo almacenado para el índice de la tecla, asegurándonos de que se almacenó correctamente time al ser presionada.
  
```c++
if (keyDownTime[vk] != 0)
```

Se obtiene el time actual al ser liberada la tecla y se calcula la duración.

```c++
DWORD duration_time = time - keyDownTime[vk];
```

Después del cálculo, la posición del arreglo se limpia.

```c++
keyDownTime[vk] = 0;
```

- dwExtraInfo: Proporciona información adicional opcional asociada al evento, usada principalmente para identificar eventos simulados o personalizados por el sistema o por una 
aplicación. 

un ejemplo de ello es cuando un proceso externo inyecta una tecla dwExtraInfo nos devuelve un numero entero el cual no microsoft no nos dice directamente de donde sale pero puedes usarlo
como una referencia a un programa que esta injectando teclas 

puedes usarlo en conjunto con la bandera LLKHF_INJECTED y LLKHF_LOWER_IL_INJECTED 

si simplemente usas tu teclado normal no se generaran eventos extra

```c++
    if (flags & LLKHF_INJECTED)
    {
        std::cout << "la tecla fue inyectada desde cualquier otro proceso" << std::endl;
    }

    if (flags & LLKHF_INJECTED)
    {
        std::cout << "la tecla fue inyectada por software desde cualquier otro proceso con menos privilegios" << std::endl;
    }

    std::cout << "Información adicional asociada al mensaje: " << dwExtraInfo << std::endl;
```
<br>
