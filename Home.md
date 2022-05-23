**Actividad 4 módulo 4**

**Daniel Ruán Aguilar   A01731921**


En este reporte se describe la actividad 4 que consiste en desarrollar una aplicación que permita interactuar con objetos gráficos, el usuario llena los  espacios, con el nombre del archivo que se va a crear, el texto que se va a escribir en el archivo y el número de veces que se van a escribir el texto indicado en el archivo.

Después de llenar los espacios, el usuario podrá dar "click" en el botón analizar y el programa entregará como resultado el número de vocales y consonantes que contiene el archivo creado.

**Explicación:** 

Primero se descargaron las librerías de pip y Pyqt5 para crear y probar la actividad.

Se realizó el entorno gráfico en QTdisigner, en el cual se creó una ventana para el interface y se guardó con terminación .ui, para posteriormente convertirlo en archivo.py e importarlo en el código de programación.

En el programa se hizo la conexión entre el código de programa y el de diseño; primero se usó la función "self" y  "clicked.connect" y de esta manera, cuando se apretara el botón, manda a llamar a las funciones Create_file y analyze. 

Con Create_file se crea un archivo.txt en el mismo lugar donde se encuentra el programa y se imprime el mensaje que el usuario ingresa la cantidad de veces que lo requiera con la función "open" y "write". Para el salto de línea entre cada mensaje, se concatenó el mensaje con el saltó de línea en Python, es decir, "\n".

Para la función analyze primero se abre el archivo nuevamente con "open" pero esta vez se lee con el caracter "r". Luego se crean dos listas con las letras vocales y consonantes que se contarán, al momento de leer cada letra en el archivo, con una condición se declara si pertenece a la lista de vocales o de consonantes y se incrementa un contador respectivamente, para finalmente mostrarlas al usuario con la función "self" y "set_text", las cuales de igual manera están vinculadas al código de diseño.

**Código de programación:**

```Py 
from act_4 import *

class Ui_act_4(QtWidgets.QMainWindow,Ui_act_4):
    def __init__(self, *args, **kwargs):
        QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
        self.setupUi(self)
        self.analizar.clicked.connect(self.Create_file)
        self.analizar.clicked.connect(self.Analyze)`


    def Create_file(self):
        
        line="\n"
        texto =  self.t_texto.text() + line

        f=open(self.t_name.text(), 'w')
        for i in range(int(self.t_line.text())):
            x = texto
            f.write(x)
        f.close()

    def Analyze(self):
        fileHandle = open(self.t_name.text(), "r")
        tot = 0
        cant=0
        vocales = ['a', 'e', 'i', 'o', 'u', 'A', 'E', 'I', 'O', 'U']
        consonantes =[ 'B', 'C', 'D', 'F', 'G', 'H', 'J', 'K', 'L', 'M', 'N', 'Ñ', 'P', 'Q', 'R', 'S', 'T', 'V', 'W', 'X', 'Y','Z', 'b','c', 'd', 'f', 'g' ,'h' ,'j' ,'k' ,'l' ,'m' ,'n' ,'ñ','p' ,'q' ,'r' ,'s' ,'t' ,'v' ,'w' ,'x' ,'y' ,'z' ]

        for char in fileHandle.read():
            if char in vocales:
                tot = tot+1
            elif char in consonantes:
                cant=cant+1

        fileHandle.close()

        self.t_nvocales.setText(str(tot))
        self.t_nconsonantes.setText(str(cant))

if __name__ == "__main__":
    app = QtWidgets.QApplication([])
    window = Ui_act_4()
    window.show()
    app.exec_()

```

**Código de diseño:**

En este código se convierte todos los parámetros del entorno gráfico a lenguaje python, tanto los pixeles de la pantalla como las dimensiones de cada componente de la ventana, es decir el botón y los cuadro de texto. Al igual que el código anterior se usa la condición if main==name para que se realicen las funciones creadas. Para que pudiera acoplarse a la raspberry se manipularon los parámetros y de esta manera se mostrara toda la ventana sin inconvenientes.

```Py

from PyQt5 import QtCore, QtGui, QtWidgets

class Ui_act_4(object):
    def setupUi(self, act_4):
        act_4.setObjectName("act_4")
        act_4.resize(540, 600)
        self.centralwidget = QtWidgets.QWidget(act_4)
        self.centralwidget.setObjectName("centralwidget")
        self.analizar = QtWidgets.QPushButton(self.centralwidget)
        self.analizar.setGeometry(QtCore.QRect(200, 330, 93, 28))
        self.analizar.setObjectName("analizar")
        self.name = QtWidgets.QLabel(self.centralwidget)
        self.name.setGeometry(QtCore.QRect(290, 110, 150, 16)) 
        self.name.setObjectName("name")
        self.texto = QtWidgets.QLabel(self.centralwidget)
        self.texto.setGeometry(QtCore.QRect(290, 180, 110, 16)) 
        self.texto.setObjectName("texto")
        self.line = QtWidgets.QLabel(self.centralwidget)
        self.line.setGeometry(QtCore.QRect(290, 250, 200, 16)) 
        self.line.setObjectName("line")
        self.t_name = QtWidgets.QLineEdit(self.centralwidget)
        self.t_name.setGeometry(QtCore.QRect(100, 110, 113, 22)) 
        self.t_name.setObjectName("t_name")
        self.t_texto = QtWidgets.QLineEdit(self.centralwidget)
        self.t_texto.setGeometry(QtCore.QRect(100, 180, 113, 22)) 
        self.t_texto.setObjectName("t_texto")
        self.t_line = QtWidgets.QLineEdit(self.centralwidget)
        self.t_line.setGeometry(QtCore.QRect(100, 250, 113, 22)) 
        self.t_line.setObjectName("t_line")
        self.t_nvocales = QtWidgets.QLineEdit(self.centralwidget)
        self.t_nvocales.setGeometry(QtCore.QRect(70, 450, 113, 22))
        self.t_nvocales.setObjectName("t_nvocales")
        self.t_nconsonantes = QtWidgets.QLineEdit(self.centralwidget)
        self.t_nconsonantes.setGeometry(QtCore.QRect(310, 450, 113, 22))
        self.t_nconsonantes.setObjectName("t_nconsonantes")
        self.nvocales = QtWidgets.QLabel(self.centralwidget)
        self.nvocales.setGeometry(QtCore.QRect(70, 410, 150, 16))
        self.nvocales.setObjectName("nvocales")
        self.nconsonantes = QtWidgets.QLabel(self.centralwidget)
        self.nconsonantes.setGeometry(QtCore.QRect(290, 410, 180, 20))
        self.nconsonantes.setObjectName("nconsonantes")
        act_4.setCentralWidget(self.centralwidget)
        self.menubar = QtWidgets.QMenuBar(act_4)
        self.menubar.setGeometry(QtCore.QRect(0, 0, 800, 26))
        self.menubar.setObjectName("menubar")
        act_4.setMenuBar(self.menubar)
        self.statusbar = QtWidgets.QStatusBar(act_4)
        self.statusbar.setObjectName("statusbar")
        act_4.setStatusBar(self.statusbar)

        self.retranslateUi(act_4)
        QtCore.QMetaObject.connectSlotsByName(act_4)

    def retranslateUi(self, act_4):
        _translate = QtCore.QCoreApplication.translate
        act_4.setWindowTitle(_translate("act_4", "MainWindow"))
        self.analizar.setText(_translate("act_4", "Analizar"))
        self.name.setText(_translate("act_4", "Nombre del archivo"))
        self.texto.setText(_translate("act_4", "Texto a escribir"))
        self.line.setText(_translate("act_4", "Número de líneas en archivo"))
        self.nvocales.setText(_translate("act_4", "Número de vocales"))
        self.nconsonantes.setText(_translate("act_4", "Número de consonantes"))


if __name__ == "__main__":
    import sys
    app = QtWidgets.QApplication(sys.argv)
    act_4 = QtWidgets.QMainWindow()
    ui = Ui_act_4()
    ui.setupUi(act_4)
    act_4.show()
    sys.exit(app.exec_())
```

**Resultados:**

Se probó en la consola de la Raspberry y al correr el programa aparece la ventana, cuando el usuario llena los espacios y da click en analizar, se crea el archivo.txt en la misma dirección y regresa la cantidad de vocales y consonantes.

![2022-05-23-134144_1920x1080_scrot](https://user-images.githubusercontent.com/93226207/169830264-25725edb-c33b-495b-bfb0-4d76d6e2df06.png)

![2022-05-23-134139_1920x1080_scrot](https://user-images.githubusercontent.com/93226207/169830128-7fb6dff4-1ea8-4a33-a265-5e8eded67f35.png)

![2022-05-23-134211_1920x1080_scrot](https://user-images.githubusercontent.com/93226207/169830296-05e61316-0089-4565-a62f-89b1cf340b7c.png)

Los códigos se anexan en este mismo repositorio.

