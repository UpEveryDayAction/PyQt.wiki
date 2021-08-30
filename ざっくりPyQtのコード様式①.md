```code
#point-1  ライブラリのimport**

from PyQt5.QtWidgets import *
from PyQt5.QtGui import QPixmap,QFont

#point-2  dbがあればここで接続

con=sqlite3.connect('employees.db')
cur = con.cursor()

#point-3  guiを作成するクラス

class Main(QWidget): # tip self=Mainインスタンス

#point-3-1 QWidgetを利用してベースを作成
    def __init__(self):
        super().__init__()
        self.setWindowTitle("kkk")
        self.setGeometry(450,150,750,600)
        self.UI()
        self.show()

#point-3-2 デザインやレイアウトを実装する関数をまとめて実行する関する
    def UI(self):
        self.mainDesighn()
        self.layouts()

#point-3-3 ボタンなどのウィジェットをつくる関数       
    def mainDesighn(self):
        self.employeeList=QListWidget()
        self.btnNew=QPushButton("New")
        self.btnNew.clicked.connect(self.addPerson)
        self.btnUpdate=QPushButton("Update")
        self.btnDelete=QPushButton("Delete")

#point-3-4 レイアウトを設定する関数
    def layouts(self):
        ###################Layouts
        self.mainLayout=QHBoxLayout()
        self.leftLayout=QFormLayout()
        self.rightMainLayout=QVBoxLayout()
        self.rightTopLayout=QHBoxLayout()
        self.rightBottomLayout=QHBoxLayout()
        ###################Child Layouts to main Layout
        self.rightMainLayout.addLayout(self.rightTopLayout)
        self.rightMainLayout.addLayout(self.rightBottomLayout)
        self.mainLayout.addLayout(self.leftLayout,40) ##tip 割合を入れることができる
        self.mainLayout.addLayout(self.rightMainLayout,60)

        ##########################adding wigdets to Layout
        self.rightTopLayout.addWidget(self.employeeList)
        self.rightBottomLayout.addWidget(self.btnNew)
        self.rightBottomLayout.addWidget(self.btnUpdate)
        self.rightBottomLayout.addWidget(self.btnDelete)
        ####################setting main window Layout
        self.setLayout(self.mainLayout)

#point-3-5 ボタンなどのウィジェットで呼び出される関数
    def AddPerson(self):
        self.newPerson=AddPerson()
        self.close()


#point-4　Mainのウィンドウのself.newbtnをクリックすると、呼び出されるウィンドウAddPerson
class AddPerson(QWidget):
    def __init__(self): #tip self=AddEmployeeインスタンス
        super().__init__()
        self.setWindowTitle("Add Employees")
        self.setGeometry(450,150,350,600)
        self.UI()
        self.show()   

    def UI(self):
        self.mainDesign()
        self.layouts()
　　　　これも上のクラスと同様

    def mainDesign(self):
        ウィジェットの作成をここでする
    
    def layouts(self):
        レイアウトの設定を上と似たようなコーディングで行う

def main():
    APP=QApplication(sys.argv)
    window=Main()
    sys.exit(APP.exec_())

if __name__ == '__main__':
    main()
```

初期で立ちあがるベースのウィンドウがこのようにあるとしたら
![Main_Window](https://github.com/UpEveryDayAction/PyQt/blob/main/image/20210830111102.jpg)
<br>
newボタンをクリックすると<br>
![newPersonクラスのウィンドウ](https://github.com/UpEveryDayAction/PyQt/blob/main/image/20210830112658.jpg)
<br>newPersonクラスのウィンドウが立ち上がる感じ。<br>