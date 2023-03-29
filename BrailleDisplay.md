
# Posible implementación de la clase BrailleDisplay:

# BrailleDisplay

El objeto `BrailleDisplay` es una clase que representa una línea braille virtual que puede recibir, almacenar y entregar datos a otra clase llamada `VirtualCell`. El objetivo es que `VirtualCell` maneje la forma en que se muestra el contenido almacenado en `BrailleDisplay`.

La clase BrailleDisplay es una implementación en Arduino de un display Braille que puede controlar la cantidad de celdas Braille que se quieran colocar con hasta 8 puntos por celda. La clase tiene varios métodos que se pueden utilizar para configurar y actualizar el contenido del display.

El constructor de la clase `BrailleDisplay` toma dos argumentos: el número de celdas en la línea braille y el número de puntos en cada celda. El objeto se inicializa llamando al método `setup`, que crea los arrays necesarios para almacenar los datos.

La clase tiene varios métodos para configurar el contenido de la línea braille virtual. `setButton` añade un botón a la página actual en una posición específica. `setRouter` añade un router a la página actual en una posición específica. `setBrailleCell` configura una celda de Braille específica con los puntos específicos.

El método `update` actualiza la página actual de la línea braille virtual. Este método empaqueta los datos de la página en un array y los envía por USB HID. Si se desea enviar los datos a través de serial o bluetooth, se puede llamar al método update pero reemplazar la línea `HID().SendReport(1, report, sizeof(report));` con el código necesario para enviar los datos por serial o bluetooth.

La clase `BrailleDisplay` también incluye un destructor que se encarga de liberar la memoria asignada dinámicamente.



En resumen La clase `BrailleDisplay` tiene los siguientes métodos:

### Constructor:
 Crea un objeto `BrailleDisplay` con un número específico de celdas y puntos por celda.
### Destructor: 
Se utiliza para liberar la memoria asignada por el objeto cuando se destruye.
### setup():
Inicializa los arrays necesarios para el objeto `BrailleDisplay`.
### `update()`: 
Actualiza la página actual del display Braille.
### `setButton(byte button)`: 
Añade un botón a la página actual en una posición específica.
### `setRouter(byte router)`: 
Añade un router a la página actual en una posición específica.
### `setBrailleCell(byte cell, byte dots)`: 
Configura una celda de Braille en una posición específica con puntos activados.

## Un ejemplo de uso de la clase `BrailleDisplay` es el siguiente:

Crear un objeto `BrailleDisplay` con 20 celdas de 8 puntos cada una.
Iniciar la comunicación serial.
Inicializar el objeto `BrailleDisplay`.
Actualizar el contenido del `BrailleDisplay` utilizando los métodos `setButton`, `setRouter` y `setBrailleCell`.
Actualizar la pantalla del `BrailleDisplay` utilizando el método `update`.

código completo:
```
#include <Arduino.h>
#include <PluggableUSB.h>
#include <HID.h>

#define NUM_CELLS 20
#define NUM_DOTS 8
#define NUM_BUTTONS 6

#include <Arduino.h>

class BrailleDisplay {
public:
    BrailleDisplay(byte cells, byte dots);
    ~BrailleDisplay();
    void setup();
    void update();
    void setButton(byte button);
    void setRouter(byte router);
    void setBrailleCell(byte cell, byte dots);
private:
    byte cells;
    byte dots;
    byte * buttonPage;
    byte * routerPage;
    byte * braillePage;
    byte * routerSet1;
    byte * routerSet2;
    byte * routerSet3;
    byte * routerKey;
    byte * rowRouterKey;
    byte * dotBrailleCell;
};

// Constructor
BrailleDisplay::BrailleDisplay(byte cells, byte dots) {
    this->cells = cells;
    this->dots = dots;
}

// Destructor
BrailleDisplay::~BrailleDisplay() {
    delete [] buttonPage;
    delete [] routerPage;
    delete [] braillePage;
    delete [] routerSet1;
    delete [] routerSet2;
    delete [] routerSet3;
    delete [] routerKey;
    delete [] rowRouterKey;
    delete [] dotBrailleCell;
}

// Inicializa los arrays necesarios
void BrailleDisplay::setup() {
    buttonPage = new byte[cells]();
    routerPage = new byte[cells]();
    braillePage = new byte[cells * dots]();
    routerSet1 = new byte[cells]();
    routerSet2 = new byte[cells]();
    routerSet3 = new byte[cells]();
    routerKey = new byte[cells]();
    rowRouterKey = new byte[cells]();
    dotBrailleCell = new byte[cells * dots]();
    
}

// Actualiza la página actual
void BrailleDisplay::update() {
    for (int i = 0; i < cells; i++) {
        Serial.write(buttonPage[i]);
        Serial.write(routerPage[i]);
        Serial.write(braillePage[i]);
        Serial.write(routerSet1[i]);
        Serial.write(routerSet2[i]);
        Serial.write(routerSet3[i]);
        Serial.write(routerKey[i]);
        Serial.write(rowRouterKey[i]);
        for (int j = 0; j < dots; j++) {
            Serial.write(dotBrailleCell[i * dots + j]);
        }
    }
}

// Añade un botón a la página actual
void BrailleDisplay::setButton(byte button) {
    buttonPage[button] = 1;
}

// Añade un router a la página actual
void BrailleDisplay::setRouter(byte router) {
    routerPage[router] = 1;
}

// Configura una celda de Braille
void BrailleDisplay::setBrailleCell(byte cell, byte dots) {
    for (int i = 0; i < dots; i++) {
        braillePage[(cell * dots) + i] = ((dots >> i) & 0x01);
    }
}

//
void readBrailleCell(byte cell, byte * dots) {
  for (int i = 0; i < NUM_DOTS; i++) {
    dots[i] = braillePage[(cell * NUM_DOTS) + i];
  }
}

// Ejemplo de uso
BrailleDisplay display(NUM_CELLS, NUM_DOTS); // Crear objeto BrailleDisplay con 20 celdas de 8 puntos cada una

void setup() {
    Serial.begin(9600); // Iniciar comunicación serial
    display.setup(); // Inicializar el objeto BrailleDisplay
}


void loop() {
  // Actualizar el contenido del BrailleDisplay
  display.setButton(5); // Añadir un botón a la página actual en la posición 5
  display.setRouter(8); // Añadir un router a la página actual en la posición 8
  display.setBrailleCell(0, 0b00001011); // Configurar la celda de Braille en la posición 0 con los puntos 1, 2 y 4 activados
  display.setBrailleCell(1, 0b00000111); // Configurar la celda de Braille en la posición 1 con los puntos 1, 2 y 3 activados
  display.update(); // Actualizar la pantalla del BrailleDisplay

  byte dots[NUM_DOTS];
  readBrailleCell(0, dots); // Leer los puntos de la celda en la posición 0
  Serial.print("Puntos de la celda 0: ");
  for (int i = 0; i < NUM_DOTS; i++) {
    Serial.print(dots[i]);
  }
  Serial.println();

}
```



La clase `BrailleDisplay` proporciona varias funciones para interactuar con una pantalla Braille a través de Arduino. A continuación, te explico cómo utilizar cada una de ellas:

`BrailleDisplay(byte cells, byte dots):` Este es el constructor de la clase `BrailleDisplay` que se utiliza para crear un objeto de pantalla Braille. Toma dos argumentos: `cells` que especifica el número de celdas de Braille en la pantalla, y `dots` que especifica el número de puntos por celda. Por ejemplo, si queremos crear una pantalla Braille con 20 celdas de 8 puntos cada una, podemos crear un objeto `BrailleDisplay` de la siguiente manera: `BrailleDisplay display(20, 6);`.

`void setup():` Este método se utiliza para inicializar los arrays necesarios para el funcionamiento de la pantalla Braille. Es importante llamar a esta función antes de utilizar cualquier otra función o método de la clase `BrailleDisplay`. Por ejemplo, después de crear el objeto de pantalla Braille, podemos llamar a `display.setup();` para inicializarlo.

`void update():` Este método se utiliza para actualizar la página actual de la pantalla Braille con el contenido actualizado. Llama a la función `HID().SendReport` para enviar un informe de actualización a la pantalla. La página actual se compone de varios elementos, incluyendo botones, routers y celdas de Braille, que se pueden configurar utilizando otras funciones de la clase `BrailleDisplay`.

`void setButton(byte button):` Este método se utiliza para añadir un botón a la página actual de la pantalla Braille. Toma un argumento `button` que especifica la posición del botón en la página actual. Por ejemplo, para añadir un botón en la posición 5 de la página actual, podemos llamar a display.setButton(5);.

`void setRouter(byte router):` Este método se utiliza para añadir un router a la página actual de la pantalla Braille. Toma un argumento `router` que especifica la posición del router en la página actual. Por ejemplo, para añadir un router en la posición 8 de la página actual, podemos llamar a `display.setRouter(8);`.

`void setBrailleCell(byte cell, byte dots):` Este método se utiliza para configurar una celda de Braille en la página actual de la pantalla. Toma dos argumentos: cell que especifica la posición de la celda en la página actual, y dots que especifica el patrón de puntos activados en la celda. El argumento dots se representa como un número binario de 6 bits, donde cada bit representa un punto en la celda (1 = punto activado, 0 = punto desactivado). Por ejemplo, para configurar la celda de Braille en la posición 0 con los puntos 1, 2 y 4 activados, podemos llamar a `display.setBrailleCell(0, 0b00001011);`.


Para actualizar un punto en particular de una celda de Braille, puedes utilizar la función `setBrailleCell` de la siguiente manera: `display.setBrailleCell(cell, dots | (1 << point));`. En esta línea de código, `cell` es la posición de la celda en la página actual, `dots` es el patrón de puntos actualmente activados en la celda, y `point` es el número del punto que deseas actualizar (de 0 a 5). En esta línea de código, el operador "|" se utiliza para combinar el patrón actual de puntos activados con un número binario que representa el punto que deseas actualizar. Por ejemplo, para activar el punto 2 de la celda de Braille en la posición 0 (asumiendo que los puntos 1, 2 y 4 ya están activados), podemos llamar a `display.setBrailleCell(0, 0b001011 | (1 << 2));`.

(0b00000001). El operador | se utiliza para combinar el patrón de puntos actual con el nuevo patrón, de modo que el punto especificado se activa (1) y los demás puntos se mantienen igual.

Es importante tener en cuenta que la función `update()` debe ser llamada después de haber utilizado las funciones `setButton()`, `setRouter()` y `setBrailleCell()` para actualizar la página actual de la pantalla Braille con el contenido actualizado. La función `update()` enviará un informe de actualización a la pantalla Braille a través de la función `HID().SendReport()`.

### función `readBrailleCell`:

La función `readBrailleCell` es utilizada para leer los puntos de una celda específica en la variable `braillePage` y guardarlos en un array de bytes llamado `dots`. La función toma dos argumentos:

`byte cell`: que indica la celda que se quiere leer, tomando valores del 0 al 19 en el ejemplo dado.
`byte *dots`: que es un puntero a un array de bytes, donde se van a guardar los puntos de la celda.
La función utiliza un bucle for que recorre los puntos de la celda específica en la variable `braillePage` y los guarda en el array `dots`. La fórmula utilizada para acceder a los puntos de la celda es `(cell * NUM_DOTS) + i`, donde `cell` es la celda que se quiere leer, `NUM_DOTS` es la cantidad de puntos por celda (8 en este caso) y i es el índice actual del bucle.

En resumen, la función `readBrailleCell` es una forma conveniente de leer los puntos de una celda específica en la variable `braillePage` y guardarlos en un array de bytes, lo que permite trabajar con los puntos de manera más sencilla y eficiente en otros lugares del código para mostrarlo en la única celda física al llamarse desde las celdas virtuales.
