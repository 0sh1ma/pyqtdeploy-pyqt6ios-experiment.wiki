Welcome to the pyqtdeploy-pyqt6ios-experiment wiki!

PyQt6 が iOS で動くと言うデモンストレーションを授業でしたくて、
とりあえず PyQt6 と iOS でコンパイルが通るように riverbankcomputingの pyqtdeploy を書き換えています。

わたしは PyQt6 についても Qt についても Python, C++ についてもあまり知識がないので、
なにか危険な書き換えをしてしまっているかもしれません。注意してください。

試してみたい場合は、

pip install PyQt6 PyQt6_sip pyqt-builder

しておきます。

さらに本リポジトリを zipでダウンロードし、展開したフォルダで

pip install -e .

してください。書き換えた pyqtdeployが使えるようになります。

その後、demo フォルダに入って、

python build-demo.py --target ios-64 --qmake /Users/xxx/Qt/6.9.1/ios/bin/qmake --verbose

などすると、xcodeproj ができます。それを xcode で開いてビルドすれば、iOSアプリが立ち上がるはずです。
（qmake のパスは環境によって書き換えてください）

-----------------------

I wanted to demonstrate running PyQt6 on iOS in my class,
so I’ve been modifying riverbankcomputing's pyqtdeploy just enough to make it compile with PyQt6 and iOS.

Since I don’t have much knowledge about PyQt6, Qt, Python, or C++,
I may have made some unsafe changes. Please be careful.

If you want to try it out:

pip install PyQt6 PyQt6_sip pyqt-builder

Then download this repository as a zip, extract it, and inside the extracted folder run:

pip install -e .


This will make the modified pyqtdeploy available.

After that, go into the demo folder and run something like:

python build-demo.py --target ios-64 --qmake /Users/xxx/Qt/6.9.1/ios/bin/qmake --verbose

This will generate an .xcodeproj.
Open it in Xcode and build — you should be able to launch the iOS app.

(Make sure to adjust the qmake path according to your environment.)