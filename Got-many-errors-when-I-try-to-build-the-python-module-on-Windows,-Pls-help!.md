D:\Github\PyQtPropertyBrowser-master\python>nmake

Microsoft (R) Program Maintenance Utility Version 14.00.24210.0
Copyright (C) Microsoft Corporation.  All rights reserved.

        "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\BIN\nmake.exe" -f Makefile.Release

Microsoft (R) Program Maintenance Utility Version 14.00.24210.0
Copyright (C) Microsoft Corporation.  All rights reserved.

        cl -c -nologo -Zc:wchar_t -FS -Zc:rvalueCast -Zc:inline -Zc:strictStrings -Zc:throwingNew -O2 -MD -W3 -w34100 -w
34189 -w44996 -w44456 -w44457 -w44458 -wd4577 -wd4467 -EHsc -DUNICODE -DWIN32 -DQPROPERTYBROWSER_DLL -DQT_NO_DEBUG -DQT_
PLUGIN -DQT_GUI_LIB -DQT_CORE_LIB -DNDEBUG -D_WINDLL -I. -I..\qt-solutions-qt-solutions\qtpropertybrowser\src -IC:\Pytho
n36-32\include -I..\..\..\Qt\Qt5.9.0\5.9\msvc2015\include -I..\..\..\Qt\Qt5.9.0\5.9\msvc2015\include\QtWidgets -I..\..\.
.\Qt\Qt5.9.0\5.9\msvc2015\include\QtGui -I..\..\..\Qt\Qt5.9.0\5.9\msvc2015\include\QtANGLE -I..\..\..\Qt\Qt5.9.0\5.9\msv
c2015\include\QtCore -Irelease -I..\..\..\Qt\Qt5.9.0\5.9\msvc2015\mkspecs\win32-msvc -Forelease\ @C:\Users\jgyuan\AppDat
a\Local\Temp\nm48CB.tmp
sipQtPropertyBrowsercmodule.cpp
sipQtPropertyBrowserQList0101QtBrowserItem.cpp
sipQtPropertyBrowserQList0101QtProperty.cpp
sipQtPropertyBrowserQSet0101QtProperty.cpp
sipQtPropertyBrowserQtAbstractEditorFactoryBase.cpp
sipQtPropertyBrowserQtAbstractPropertyBrowser.cpp
sipQtPropertyBrowserQtAbstractPropertyManager.cpp
sipQtPropertyBrowserQtBoolPropertyManager.cpp
sipQtPropertyBrowserQtBrowserItem.cpp
sipQtPropertyBrowserQtButtonPropertyBrowser.cpp
sipQtPropertyBrowserQtCharEditorFactory.cpp
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(193): error C2039: 'createProperty': is not a member of 'QtCharEditorFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(290): note: see declaration of 'QtCharEditorFactory
'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(209): error C2039: 'uninitializeProperty': is not a member of 'QtCharEdito
rFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(290): note: see declaration of 'QtCharEditorFactory
'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(227): error C2039: 'initializeProperty': is not a member of 'QtCharEditorF
actory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(290): note: see declaration of 'QtCharEditorFactory
'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(244): error C2039: 'echoMode': is not a member of 'QtCharEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(290): note: see declaration of 'QtCharEditorFactory
'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(259): error C2039: 'displayText': is not a member of 'QtCharEditorFactory'

..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(290): note: see declaration of 'QtCharEditorFactory
'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(274): error C2039: 'valueText': is not a member of 'QtCharEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(290): note: see declaration of 'QtCharEditorFactory
'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(289): error C2039: 'valueIcon': is not a member of 'QtCharEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(290): note: see declaration of 'QtCharEditorFactory
'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(304): error C2039: 'hasValue': is not a member of 'QtCharEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(290): note: see declaration of 'QtCharEditorFactory
'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(478): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access pr
otected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(478): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of
non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(483): error C2248: 'QtAbstractPropertyManager::valueIcon': cannot access p
rotected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(483): error C2352: 'QtAbstractPropertyManager::valueIcon': illegal call of
 non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(488): error C2248: 'QtAbstractPropertyManager::displayText': cannot access
 protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(488): error C2352: 'QtAbstractPropertyManager::displayText': illegal call
of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(493): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access pr
otected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(493): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call of
non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(498): error C2248: 'QtAbstractPropertyManager::createProperty': cannot acc
ess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(498): error C2352: 'QtAbstractPropertyManager::createProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(503): error C2248: 'QtCharPropertyManager::valueText': cannot access prote
cted member declared in class 'QtCharPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(336): note: see
 declaration of 'QtCharPropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(322): note: see
 declaration of 'QtCharPropertyManager'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(503): error C2352: 'QtCharPropertyManager::valueText': illegal call of non
-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(336): note: see
 declaration of 'QtCharPropertyManager::valueText'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(508): error C2248: 'QtCharPropertyManager::initializeProperty': cannot acc
ess protected member declared in class 'QtCharPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(337): note: see
 declaration of 'QtCharPropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(322): note: see
 declaration of 'QtCharPropertyManager'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(508): error C2352: 'QtCharPropertyManager::initializeProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(337): note: see
 declaration of 'QtCharPropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(513): error C2248: 'QtCharPropertyManager::uninitializeProperty': cannot a
ccess protected member declared in class 'QtCharPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(338): note: see
 declaration of 'QtCharPropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(322): note: see
 declaration of 'QtCharPropertyManager'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(513): error C2352: 'QtCharPropertyManager::uninitializeProperty': illegal
call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(338): note: see
 declaration of 'QtCharPropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtCharEditorFactor
y *' to 'QtCharPropertyManager *'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires reinterpr
et_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(1174): error C2440: 'static_cast': cannot convert from 'QtCharEditorFactor
y *' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtCharEditorFactory.cpp(1174): note: Types pointed to are unrelated; conversion requires reinterpr
et_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtCharPropertyManager.cpp
sipQtPropertyBrowserQtCheckBoxFactory.cpp
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(190): error C2039: 'createProperty': is not a member of 'QtCheckBoxFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(126): note: see declaration of 'QtCheckBoxFactory'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(206): error C2039: 'uninitializeProperty': is not a member of 'QtCheckBoxFac
tory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(126): note: see declaration of 'QtCheckBoxFactory'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(224): error C2039: 'initializeProperty': is not a member of 'QtCheckBoxFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(126): note: see declaration of 'QtCheckBoxFactory'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(241): error C2039: 'echoMode': is not a member of 'QtCheckBoxFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(126): note: see declaration of 'QtCheckBoxFactory'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(256): error C2039: 'displayText': is not a member of 'QtCheckBoxFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(126): note: see declaration of 'QtCheckBoxFactory'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(271): error C2039: 'valueText': is not a member of 'QtCheckBoxFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(126): note: see declaration of 'QtCheckBoxFactory'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(286): error C2039: 'valueIcon': is not a member of 'QtCheckBoxFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(126): note: see declaration of 'QtCheckBoxFactory'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(301): error C2039: 'hasValue': is not a member of 'QtCheckBoxFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(126): note: see declaration of 'QtCheckBoxFactory'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(475): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access prot
ected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(475): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of no
n-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(480): error C2248: 'QtAbstractPropertyManager::displayText': cannot access p
rotected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(480): error C2352: 'QtAbstractPropertyManager::displayText': illegal call of
 non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(485): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access prot
ected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(485): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call of no
n-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(490): error C2248: 'QtAbstractPropertyManager::createProperty': cannot acces
s protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(490): error C2352: 'QtAbstractPropertyManager::createProperty': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(495): error C2248: 'QtBoolPropertyManager::valueText': cannot access protect
ed member declared in class 'QtBoolPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(127): note: see
 declaration of 'QtBoolPropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(110): note: see
 declaration of 'QtBoolPropertyManager'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(495): error C2352: 'QtBoolPropertyManager::valueText': illegal call of non-s
tatic member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(127): note: see
 declaration of 'QtBoolPropertyManager::valueText'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(500): error C2248: 'QtBoolPropertyManager::valueIcon': cannot access protect
ed member declared in class 'QtBoolPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(128): note: see
 declaration of 'QtBoolPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(110): note: see
 declaration of 'QtBoolPropertyManager'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(500): error C2352: 'QtBoolPropertyManager::valueIcon': illegal call of non-s
tatic member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(128): note: see
 declaration of 'QtBoolPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(505): error C2248: 'QtBoolPropertyManager::initializeProperty': cannot acces
s protected member declared in class 'QtBoolPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(129): note: see
 declaration of 'QtBoolPropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(110): note: see
 declaration of 'QtBoolPropertyManager'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(505): error C2352: 'QtBoolPropertyManager::initializeProperty': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(129): note: see
 declaration of 'QtBoolPropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(510): error C2248: 'QtBoolPropertyManager::uninitializeProperty': cannot acc
ess protected member declared in class 'QtBoolPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(130): note: see
 declaration of 'QtBoolPropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(110): note: see
 declaration of 'QtBoolPropertyManager'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(510): error C2352: 'QtBoolPropertyManager::uninitializeProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(130): note: see
 declaration of 'QtBoolPropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(1168): error C2440: 'static_cast': cannot convert from 'QtCheckBoxFactory *'
 to 'QtBoolPropertyManager *'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(1168): note: Types pointed to are unrelated; conversion requires reinterpret
_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtCheckBoxFactory *'
 to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtCheckBoxFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires reinterpret
_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtColorEditorFactory.cpp
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(196): error C2039: 'createProperty': is not a member of 'QtColorEditorFac
tory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(360): note: see declaration of 'QtColorEditorFactor
y'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(212): error C2039: 'uninitializeProperty': is not a member of 'QtColorEdi
torFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(360): note: see declaration of 'QtColorEditorFactor
y'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(230): error C2039: 'initializeProperty': is not a member of 'QtColorEdito
rFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(360): note: see declaration of 'QtColorEditorFactor
y'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(247): error C2039: 'echoMode': is not a member of 'QtColorEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(360): note: see declaration of 'QtColorEditorFactor
y'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(262): error C2039: 'displayText': is not a member of 'QtColorEditorFactor
y'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(360): note: see declaration of 'QtColorEditorFactor
y'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(277): error C2039: 'valueText': is not a member of 'QtColorEditorFactory'

..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(360): note: see declaration of 'QtColorEditorFactor
y'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(292): error C2039: 'valueIcon': is not a member of 'QtColorEditorFactory'

..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(360): note: see declaration of 'QtColorEditorFactor
y'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(307): error C2039: 'hasValue': is not a member of 'QtColorEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(360): note: see declaration of 'QtColorEditorFactor
y'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(481): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access p
rotected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(481): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of
 non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(486): error C2248: 'QtAbstractPropertyManager::displayText': cannot acces
s protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(486): error C2352: 'QtAbstractPropertyManager::displayText': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(491): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access p
rotected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(491): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call of
 non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(496): error C2248: 'QtAbstractPropertyManager::createProperty': cannot ac
cess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(496): error C2352: 'QtAbstractPropertyManager::createProperty': illegal c
all of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(501): error C2248: 'QtColorPropertyManager::valueText': cannot access pro
tected member declared in class 'QtColorPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(725): note: see
 declaration of 'QtColorPropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(709): note: see
 declaration of 'QtColorPropertyManager'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(501): error C2352: 'QtColorPropertyManager::valueText': illegal call of n
on-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(725): note: see
 declaration of 'QtColorPropertyManager::valueText'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(506): error C2248: 'QtColorPropertyManager::valueIcon': cannot access pro
tected member declared in class 'QtColorPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(726): note: see
 declaration of 'QtColorPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(709): note: see
 declaration of 'QtColorPropertyManager'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(506): error C2352: 'QtColorPropertyManager::valueIcon': illegal call of n
on-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(726): note: see
 declaration of 'QtColorPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(511): error C2248: 'QtColorPropertyManager::initializeProperty': cannot a
ccess protected member declared in class 'QtColorPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(727): note: see
 declaration of 'QtColorPropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(709): note: see
 declaration of 'QtColorPropertyManager'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(511): error C2352: 'QtColorPropertyManager::initializeProperty': illegal
call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(727): note: see
 declaration of 'QtColorPropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(516): error C2248: 'QtColorPropertyManager::uninitializeProperty': cannot
 access protected member declared in class 'QtColorPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(728): note: see
 declaration of 'QtColorPropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(709): note: see
 declaration of 'QtColorPropertyManager'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(516): error C2352: 'QtColorPropertyManager::uninitializeProperty': illega
l call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(728): note: see
 declaration of 'QtColorPropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(1174): error C2440: 'static_cast': cannot convert from 'QtColorEditorFact
ory *' to 'QtColorPropertyManager *'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(1174): note: Types pointed to are unrelated; conversion requires reinterp
ret_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(1177): error C2440: 'static_cast': cannot convert from 'QtColorEditorFact
ory *' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtColorEditorFactory.cpp(1177): note: Types pointed to are unrelated; conversion requires reinterp
ret_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtColorPropertyManager.cpp
sipQtPropertyBrowserQtCursorEditorFactory.cpp
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(193): error C2039: 'createProperty': is not a member of 'QtCursorEditorF
actory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(338): note: see declaration of 'QtCursorEditorFacto
ry'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(209): error C2039: 'uninitializeProperty': is not a member of 'QtCursorE
ditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(338): note: see declaration of 'QtCursorEditorFacto
ry'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(227): error C2039: 'initializeProperty': is not a member of 'QtCursorEdi
torFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(338): note: see declaration of 'QtCursorEditorFacto
ry'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(244): error C2039: 'echoMode': is not a member of 'QtCursorEditorFactory
'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(338): note: see declaration of 'QtCursorEditorFacto
ry'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(259): error C2039: 'displayText': is not a member of 'QtCursorEditorFact
ory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(338): note: see declaration of 'QtCursorEditorFacto
ry'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(274): error C2039: 'valueText': is not a member of 'QtCursorEditorFactor
y'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(338): note: see declaration of 'QtCursorEditorFacto
ry'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(289): error C2039: 'valueIcon': is not a member of 'QtCursorEditorFactor
y'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(338): note: see declaration of 'QtCursorEditorFacto
ry'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(304): error C2039: 'hasValue': is not a member of 'QtCursorEditorFactory
'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(338): note: see declaration of 'QtCursorEditorFacto
ry'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(478): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access
protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(478): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call o
f non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(483): error C2248: 'QtAbstractPropertyManager::displayText': cannot acce
ss protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(483): error C2352: 'QtAbstractPropertyManager::displayText': illegal cal
l of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(488): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access
protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(488): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call o
f non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(493): error C2248: 'QtAbstractPropertyManager::createProperty': cannot a
ccess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(493): error C2352: 'QtAbstractPropertyManager::createProperty': illegal
call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(498): error C2248: 'QtCursorPropertyManager::valueText': cannot access p
rotected member declared in class 'QtCursorPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(755): note: see
 declaration of 'QtCursorPropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(739): note: see
 declaration of 'QtCursorPropertyManager'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(498): error C2352: 'QtCursorPropertyManager::valueText': illegal call of
 non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(755): note: see
 declaration of 'QtCursorPropertyManager::valueText'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(503): error C2248: 'QtCursorPropertyManager::valueIcon': cannot access p
rotected member declared in class 'QtCursorPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(756): note: see
 declaration of 'QtCursorPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(739): note: see
 declaration of 'QtCursorPropertyManager'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(503): error C2352: 'QtCursorPropertyManager::valueIcon': illegal call of
 non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(756): note: see
 declaration of 'QtCursorPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(508): error C2248: 'QtCursorPropertyManager::initializeProperty': cannot
 access protected member declared in class 'QtCursorPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(757): note: see
 declaration of 'QtCursorPropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(739): note: see
 declaration of 'QtCursorPropertyManager'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(508): error C2352: 'QtCursorPropertyManager::initializeProperty': illega
l call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(757): note: see
 declaration of 'QtCursorPropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(513): error C2248: 'QtCursorPropertyManager::uninitializeProperty': cann
ot access protected member declared in class 'QtCursorPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(758): note: see
 declaration of 'QtCursorPropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(739): note: see
 declaration of 'QtCursorPropertyManager'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(513): error C2352: 'QtCursorPropertyManager::uninitializeProperty': ille
gal call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(758): note: see
 declaration of 'QtCursorPropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtCursorEditorFa
ctory *' to 'QtCursorPropertyManager *'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires reinter
pret_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(1174): error C2440: 'static_cast': cannot convert from 'QtCursorEditorFa
ctory *' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtCursorEditorFactory.cpp(1174): note: Types pointed to are unrelated; conversion requires reinter
pret_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtCursorPropertyManager.cpp
sipQtPropertyBrowserQtDateEditFactory.cpp
.\sipQtPropertyBrowserQtDateEditFactory.cpp(193): error C2039: 'createProperty': is not a member of 'QtDateEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(200): note: see declaration of 'QtDateEditFactory'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(209): error C2039: 'uninitializeProperty': is not a member of 'QtDateEditFac
tory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(200): note: see declaration of 'QtDateEditFactory'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(227): error C2039: 'initializeProperty': is not a member of 'QtDateEditFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(200): note: see declaration of 'QtDateEditFactory'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(244): error C2039: 'echoMode': is not a member of 'QtDateEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(200): note: see declaration of 'QtDateEditFactory'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(259): error C2039: 'displayText': is not a member of 'QtDateEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(200): note: see declaration of 'QtDateEditFactory'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(274): error C2039: 'valueText': is not a member of 'QtDateEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(200): note: see declaration of 'QtDateEditFactory'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(289): error C2039: 'valueIcon': is not a member of 'QtDateEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(200): note: see declaration of 'QtDateEditFactory'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(304): error C2039: 'hasValue': is not a member of 'QtDateEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(200): note: see declaration of 'QtDateEditFactory'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(478): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access prot
ected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(478): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of no
n-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(483): error C2248: 'QtAbstractPropertyManager::valueIcon': cannot access pro
tected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(483): error C2352: 'QtAbstractPropertyManager::valueIcon': illegal call of n
on-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(488): error C2248: 'QtAbstractPropertyManager::displayText': cannot access p
rotected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(488): error C2352: 'QtAbstractPropertyManager::displayText': illegal call of
 non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(493): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access prot
ected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(493): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call of no
n-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(498): error C2248: 'QtAbstractPropertyManager::createProperty': cannot acces
s protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(498): error C2352: 'QtAbstractPropertyManager::createProperty': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(503): error C2248: 'QtDatePropertyManager::valueText': cannot access protect
ed member declared in class 'QtDatePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(236): note: see
 declaration of 'QtDatePropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(216): note: see
 declaration of 'QtDatePropertyManager'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(503): error C2352: 'QtDatePropertyManager::valueText': illegal call of non-s
tatic member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(236): note: see
 declaration of 'QtDatePropertyManager::valueText'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(508): error C2248: 'QtDatePropertyManager::initializeProperty': cannot acces
s protected member declared in class 'QtDatePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(237): note: see
 declaration of 'QtDatePropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(216): note: see
 declaration of 'QtDatePropertyManager'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(508): error C2352: 'QtDatePropertyManager::initializeProperty': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(237): note: see
 declaration of 'QtDatePropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(513): error C2248: 'QtDatePropertyManager::uninitializeProperty': cannot acc
ess protected member declared in class 'QtDatePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(238): note: see
 declaration of 'QtDatePropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(216): note: see
 declaration of 'QtDatePropertyManager'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(513): error C2352: 'QtDatePropertyManager::uninitializeProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(238): note: see
 declaration of 'QtDatePropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtDateEditFactory *'
 to 'QtDatePropertyManager *'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires reinterpret
_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtDateEditFactory.cpp(1174): error C2440: 'static_cast': cannot convert from 'QtDateEditFactory *'
 to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtDateEditFactory.cpp(1174): note: Types pointed to are unrelated; conversion requires reinterpret
_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtDatePropertyManager.cpp
sipQtPropertyBrowserQtDateTimeEditFactory.cpp
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(193): error C2039: 'createProperty': is not a member of 'QtDateTimeEditF
actory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(246): note: see declaration of 'QtDateTimeEditFacto
ry'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(209): error C2039: 'uninitializeProperty': is not a member of 'QtDateTim
eEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(246): note: see declaration of 'QtDateTimeEditFacto
ry'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(227): error C2039: 'initializeProperty': is not a member of 'QtDateTimeE
ditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(246): note: see declaration of 'QtDateTimeEditFacto
ry'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(244): error C2039: 'echoMode': is not a member of 'QtDateTimeEditFactory
'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(246): note: see declaration of 'QtDateTimeEditFacto
ry'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(259): error C2039: 'displayText': is not a member of 'QtDateTimeEditFact
ory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(246): note: see declaration of 'QtDateTimeEditFacto
ry'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(274): error C2039: 'valueText': is not a member of 'QtDateTimeEditFactor
y'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(246): note: see declaration of 'QtDateTimeEditFacto
ry'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(289): error C2039: 'valueIcon': is not a member of 'QtDateTimeEditFactor
y'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(246): note: see declaration of 'QtDateTimeEditFacto
ry'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(304): error C2039: 'hasValue': is not a member of 'QtDateTimeEditFactory
'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(246): note: see declaration of 'QtDateTimeEditFacto
ry'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(478): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access
protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(478): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call o
f non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(483): error C2248: 'QtAbstractPropertyManager::valueIcon': cannot access
 protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(483): error C2352: 'QtAbstractPropertyManager::valueIcon': illegal call
of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(488): error C2248: 'QtAbstractPropertyManager::displayText': cannot acce
ss protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(488): error C2352: 'QtAbstractPropertyManager::displayText': illegal cal
l of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(493): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access
protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(493): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call o
f non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(498): error C2248: 'QtAbstractPropertyManager::createProperty': cannot a
ccess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(498): error C2352: 'QtAbstractPropertyManager::createProperty': illegal
call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(503): error C2248: 'QtDateTimePropertyManager::valueText': cannot access
 protected member declared in class 'QtDateTimePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(286): note: see
 declaration of 'QtDateTimePropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(272): note: see
 declaration of 'QtDateTimePropertyManager'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(503): error C2352: 'QtDateTimePropertyManager::valueText': illegal call
of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(286): note: see
 declaration of 'QtDateTimePropertyManager::valueText'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(508): error C2248: 'QtDateTimePropertyManager::initializeProperty': cann
ot access protected member declared in class 'QtDateTimePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(287): note: see
 declaration of 'QtDateTimePropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(272): note: see
 declaration of 'QtDateTimePropertyManager'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(508): error C2352: 'QtDateTimePropertyManager::initializeProperty': ille
gal call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(287): note: see
 declaration of 'QtDateTimePropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(513): error C2248: 'QtDateTimePropertyManager::uninitializeProperty': ca
nnot access protected member declared in class 'QtDateTimePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(288): note: see
 declaration of 'QtDateTimePropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(272): note: see
 declaration of 'QtDateTimePropertyManager'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(513): error C2352: 'QtDateTimePropertyManager::uninitializeProperty': il
legal call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(288): note: see
 declaration of 'QtDateTimePropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtDateTimeEditFa
ctory *' to 'QtDateTimePropertyManager *'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires reinter
pret_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(1174): error C2440: 'static_cast': cannot convert from 'QtDateTimeEditFa
ctory *' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtDateTimeEditFactory.cpp(1174): note: Types pointed to are unrelated; conversion requires reinter
pret_cast, C-style cast or function-style cast
Generating Code...
Compiling...
sipQtPropertyBrowserQtDateTimePropertyManager.cpp
sipQtPropertyBrowserQtDoublePropertyManager.cpp
sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(190): error C2039: 'createProperty': is not a member of 'QtDoubleSpinBo
xFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(149): note: see declaration of 'QtDoubleSpinBoxFact
ory'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(206): error C2039: 'uninitializeProperty': is not a member of 'QtDouble
SpinBoxFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(149): note: see declaration of 'QtDoubleSpinBoxFact
ory'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(224): error C2039: 'initializeProperty': is not a member of 'QtDoubleSp
inBoxFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(149): note: see declaration of 'QtDoubleSpinBoxFact
ory'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(241): error C2039: 'echoMode': is not a member of 'QtDoubleSpinBoxFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(149): note: see declaration of 'QtDoubleSpinBoxFact
ory'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(256): error C2039: 'displayText': is not a member of 'QtDoubleSpinBoxFa
ctory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(149): note: see declaration of 'QtDoubleSpinBoxFact
ory'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(271): error C2039: 'valueText': is not a member of 'QtDoubleSpinBoxFact
ory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(149): note: see declaration of 'QtDoubleSpinBoxFact
ory'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(286): error C2039: 'valueIcon': is not a member of 'QtDoubleSpinBoxFact
ory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(149): note: see declaration of 'QtDoubleSpinBoxFact
ory'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(301): error C2039: 'hasValue': is not a member of 'QtDoubleSpinBoxFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(149): note: see declaration of 'QtDoubleSpinBoxFact
ory'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(475): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access
 protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(475): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call
of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(480): error C2248: 'QtAbstractPropertyManager::valueIcon': cannot acces
s protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(480): error C2352: 'QtAbstractPropertyManager::valueIcon': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(485): error C2248: 'QtAbstractPropertyManager::displayText': cannot acc
ess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(485): error C2352: 'QtAbstractPropertyManager::displayText': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(490): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access
 protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(490): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call
of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(495): error C2248: 'QtAbstractPropertyManager::createProperty': cannot
access protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(495): error C2352: 'QtAbstractPropertyManager::createProperty': illegal
 call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(500): error C2248: 'QtDoublePropertyManager::valueText': cannot access
protected member declared in class 'QtDoublePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(168): note: see
 declaration of 'QtDoublePropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(139): note: see
 declaration of 'QtDoublePropertyManager'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(500): error C2352: 'QtDoublePropertyManager::valueText': illegal call o
f non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(168): note: see
 declaration of 'QtDoublePropertyManager::valueText'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(505): error C2248: 'QtDoublePropertyManager::initializeProperty': canno
t access protected member declared in class 'QtDoublePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(169): note: see
 declaration of 'QtDoublePropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(139): note: see
 declaration of 'QtDoublePropertyManager'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(505): error C2352: 'QtDoublePropertyManager::initializeProperty': illeg
al call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(169): note: see
 declaration of 'QtDoublePropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(510): error C2248: 'QtDoublePropertyManager::uninitializeProperty': can
not access protected member declared in class 'QtDoublePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(170): note: see
 declaration of 'QtDoublePropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(139): note: see
 declaration of 'QtDoublePropertyManager'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(510): error C2352: 'QtDoublePropertyManager::uninitializeProperty': ill
egal call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(170): note: see
 declaration of 'QtDoublePropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(1168): error C2440: 'static_cast': cannot convert from 'QtDoubleSpinBox
Factory *' to 'QtDoublePropertyManager *'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(1168): note: Types pointed to are unrelated; conversion requires reinte
rpret_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtDoubleSpinBox
Factory *' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtDoubleSpinBoxFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires reinte
rpret_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtEnumEditorFactory.cpp
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(196): error C2039: 'createProperty': is not a member of 'QtEnumEditorFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(312): note: see declaration of 'QtEnumEditorFactory
'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(212): error C2039: 'uninitializeProperty': is not a member of 'QtEnumEdito
rFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(312): note: see declaration of 'QtEnumEditorFactory
'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(230): error C2039: 'initializeProperty': is not a member of 'QtEnumEditorF
actory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(312): note: see declaration of 'QtEnumEditorFactory
'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(247): error C2039: 'echoMode': is not a member of 'QtEnumEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(312): note: see declaration of 'QtEnumEditorFactory
'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(262): error C2039: 'displayText': is not a member of 'QtEnumEditorFactory'

..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(312): note: see declaration of 'QtEnumEditorFactory
'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(277): error C2039: 'valueText': is not a member of 'QtEnumEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(312): note: see declaration of 'QtEnumEditorFactory
'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(292): error C2039: 'valueIcon': is not a member of 'QtEnumEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(312): note: see declaration of 'QtEnumEditorFactory
'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(307): error C2039: 'hasValue': is not a member of 'QtEnumEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(312): note: see declaration of 'QtEnumEditorFactory
'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(481): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access pr
otected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(481): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of
non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(486): error C2248: 'QtAbstractPropertyManager::displayText': cannot access
 protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(486): error C2352: 'QtAbstractPropertyManager::displayText': illegal call
of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(491): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access pr
otected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(491): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call of
non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(496): error C2248: 'QtAbstractPropertyManager::createProperty': cannot acc
ess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(496): error C2352: 'QtAbstractPropertyManager::createProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(501): error C2248: 'QtEnumPropertyManager::valueText': cannot access prote
cted member declared in class 'QtEnumPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(598): note: see
 declaration of 'QtEnumPropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(578): note: see
 declaration of 'QtEnumPropertyManager'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(501): error C2352: 'QtEnumPropertyManager::valueText': illegal call of non
-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(598): note: see
 declaration of 'QtEnumPropertyManager::valueText'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(506): error C2248: 'QtEnumPropertyManager::valueIcon': cannot access prote
cted member declared in class 'QtEnumPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(599): note: see
 declaration of 'QtEnumPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(578): note: see
 declaration of 'QtEnumPropertyManager'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(506): error C2352: 'QtEnumPropertyManager::valueIcon': illegal call of non
-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(599): note: see
 declaration of 'QtEnumPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(511): error C2248: 'QtEnumPropertyManager::initializeProperty': cannot acc
ess protected member declared in class 'QtEnumPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(600): note: see
 declaration of 'QtEnumPropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(578): note: see
 declaration of 'QtEnumPropertyManager'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(511): error C2352: 'QtEnumPropertyManager::initializeProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(600): note: see
 declaration of 'QtEnumPropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(516): error C2248: 'QtEnumPropertyManager::uninitializeProperty': cannot a
ccess protected member declared in class 'QtEnumPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(601): note: see
 declaration of 'QtEnumPropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(578): note: see
 declaration of 'QtEnumPropertyManager'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(516): error C2352: 'QtEnumPropertyManager::uninitializeProperty': illegal
call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(601): note: see
 declaration of 'QtEnumPropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(1174): error C2440: 'static_cast': cannot convert from 'QtEnumEditorFactor
y *' to 'QtEnumPropertyManager *'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(1174): note: Types pointed to are unrelated; conversion requires reinterpr
et_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(1177): error C2440: 'static_cast': cannot convert from 'QtEnumEditorFactor
y *' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtEnumEditorFactory.cpp(1177): note: Types pointed to are unrelated; conversion requires reinterpr
et_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtEnumPropertyManager.cpp
sipQtPropertyBrowserQtFlagPropertyManager.cpp
sipQtPropertyBrowserQtFontEditorFactory.cpp
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(202): error C2039: 'createProperty': is not a member of 'QtFontEditorFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(382): note: see declaration of 'QtFontEditorFactory
'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(218): error C2039: 'uninitializeProperty': is not a member of 'QtFontEdito
rFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(382): note: see declaration of 'QtFontEditorFactory
'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(236): error C2039: 'initializeProperty': is not a member of 'QtFontEditorF
actory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(382): note: see declaration of 'QtFontEditorFactory
'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(253): error C2039: 'echoMode': is not a member of 'QtFontEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(382): note: see declaration of 'QtFontEditorFactory
'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(268): error C2039: 'displayText': is not a member of 'QtFontEditorFactory'

..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(382): note: see declaration of 'QtFontEditorFactory
'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(283): error C2039: 'valueText': is not a member of 'QtFontEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(382): note: see declaration of 'QtFontEditorFactory
'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(298): error C2039: 'valueIcon': is not a member of 'QtFontEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(382): note: see declaration of 'QtFontEditorFactory
'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(313): error C2039: 'hasValue': is not a member of 'QtFontEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(382): note: see declaration of 'QtFontEditorFactory
'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(487): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access pr
otected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(487): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of
non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(492): error C2248: 'QtAbstractPropertyManager::displayText': cannot access
 protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(492): error C2352: 'QtAbstractPropertyManager::displayText': illegal call
of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(497): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access pr
otected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(497): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call of
non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(502): error C2248: 'QtAbstractPropertyManager::createProperty': cannot acc
ess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(502): error C2352: 'QtAbstractPropertyManager::createProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(507): error C2248: 'QtFontPropertyManager::valueText': cannot access prote
cted member declared in class 'QtFontPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(691): note: see
 declaration of 'QtFontPropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(673): note: see
 declaration of 'QtFontPropertyManager'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(507): error C2352: 'QtFontPropertyManager::valueText': illegal call of non
-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(691): note: see
 declaration of 'QtFontPropertyManager::valueText'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(512): error C2248: 'QtFontPropertyManager::valueIcon': cannot access prote
cted member declared in class 'QtFontPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(692): note: see
 declaration of 'QtFontPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(673): note: see
 declaration of 'QtFontPropertyManager'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(512): error C2352: 'QtFontPropertyManager::valueIcon': illegal call of non
-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(692): note: see
 declaration of 'QtFontPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(517): error C2248: 'QtFontPropertyManager::initializeProperty': cannot acc
ess protected member declared in class 'QtFontPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(693): note: see
 declaration of 'QtFontPropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(673): note: see
 declaration of 'QtFontPropertyManager'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(517): error C2352: 'QtFontPropertyManager::initializeProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(693): note: see
 declaration of 'QtFontPropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(522): error C2248: 'QtFontPropertyManager::uninitializeProperty': cannot a
ccess protected member declared in class 'QtFontPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(694): note: see
 declaration of 'QtFontPropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(673): note: see
 declaration of 'QtFontPropertyManager'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(522): error C2352: 'QtFontPropertyManager::uninitializeProperty': illegal
call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(694): note: see
 declaration of 'QtFontPropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(1180): error C2440: 'static_cast': cannot convert from 'QtFontEditorFactor
y *' to 'QtFontPropertyManager *'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(1180): note: Types pointed to are unrelated; conversion requires reinterpr
et_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(1183): error C2440: 'static_cast': cannot convert from 'QtFontEditorFactor
y *' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtFontEditorFactory.cpp(1183): note: Types pointed to are unrelated; conversion requires reinterpr
et_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtFontPropertyManager.cpp
sipQtPropertyBrowserQtGroupBoxPropertyBrowser.cpp
sipQtPropertyBrowserQtGroupPropertyManager.cpp
sipQtPropertyBrowserQtIntPropertyManager.cpp
sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(193): error C2039: 'createProperty': is not a member of 'QtKeySeque
nceEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(268): note: see declaration of 'QtKeySequenceEditor
Factory'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(209): error C2039: 'uninitializeProperty': is not a member of 'QtKe
ySequenceEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(268): note: see declaration of 'QtKeySequenceEditor
Factory'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(227): error C2039: 'initializeProperty': is not a member of 'QtKeyS
equenceEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(268): note: see declaration of 'QtKeySequenceEditor
Factory'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(244): error C2039: 'echoMode': is not a member of 'QtKeySequenceEdi
torFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(268): note: see declaration of 'QtKeySequenceEditor
Factory'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(259): error C2039: 'displayText': is not a member of 'QtKeySequence
EditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(268): note: see declaration of 'QtKeySequenceEditor
Factory'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(274): error C2039: 'valueText': is not a member of 'QtKeySequenceEd
itorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(268): note: see declaration of 'QtKeySequenceEditor
Factory'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(289): error C2039: 'valueIcon': is not a member of 'QtKeySequenceEd
itorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(268): note: see declaration of 'QtKeySequenceEditor
Factory'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(304): error C2039: 'hasValue': is not a member of 'QtKeySequenceEdi
torFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(268): note: see declaration of 'QtKeySequenceEditor
Factory'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(478): error C2248: 'QtAbstractPropertyManager::hasValue': cannot ac
cess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(478): error C2352: 'QtAbstractPropertyManager::hasValue': illegal c
all of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(483): error C2248: 'QtAbstractPropertyManager::valueIcon': cannot a
ccess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(483): error C2352: 'QtAbstractPropertyManager::valueIcon': illegal
call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(488): error C2248: 'QtAbstractPropertyManager::displayText': cannot
 access protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(488): error C2352: 'QtAbstractPropertyManager::displayText': illega
l call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(493): error C2248: 'QtAbstractPropertyManager::echoMode': cannot ac
cess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(493): error C2352: 'QtAbstractPropertyManager::echoMode': illegal c
all of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(498): error C2248: 'QtAbstractPropertyManager::createProperty': can
not access protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(498): error C2352: 'QtAbstractPropertyManager::createProperty': ill
egal call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(503): error C2248: 'QtKeySequencePropertyManager::valueText': canno
t access protected member declared in class 'QtKeySequencePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(311): note: see
 declaration of 'QtKeySequencePropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(297): note: see
 declaration of 'QtKeySequencePropertyManager'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(503): error C2352: 'QtKeySequencePropertyManager::valueText': illeg
al call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(311): note: see
 declaration of 'QtKeySequencePropertyManager::valueText'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(508): error C2248: 'QtKeySequencePropertyManager::initializePropert
y': cannot access protected member declared in class 'QtKeySequencePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(312): note: see
 declaration of 'QtKeySequencePropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(297): note: see
 declaration of 'QtKeySequencePropertyManager'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(508): error C2352: 'QtKeySequencePropertyManager::initializePropert
y': illegal call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(312): note: see
 declaration of 'QtKeySequencePropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(513): error C2248: 'QtKeySequencePropertyManager::uninitializePrope
rty': cannot access protected member declared in class 'QtKeySequencePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(313): note: see
 declaration of 'QtKeySequencePropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(297): note: see
 declaration of 'QtKeySequencePropertyManager'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(513): error C2352: 'QtKeySequencePropertyManager::uninitializePrope
rty': illegal call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(313): note: see
 declaration of 'QtKeySequencePropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtKeySequen
ceEditorFactory *' to 'QtKeySequencePropertyManager *'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires re
interpret_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(1174): error C2440: 'static_cast': cannot convert from 'QtKeySequen
ceEditorFactory *' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtKeySequenceEditorFactory.cpp(1174): note: Types pointed to are unrelated; conversion requires re
interpret_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtKeySequencePropertyManager.cpp
sipQtPropertyBrowserQtLineEditFactory.cpp
.\sipQtPropertyBrowserQtLineEditFactory.cpp(189): error C2039: 'createProperty': is not a member of 'QtLineEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(175): note: see declaration of 'QtLineEditFactory'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(205): error C2039: 'uninitializeProperty': is not a member of 'QtLineEditFac
tory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(175): note: see declaration of 'QtLineEditFactory'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(223): error C2039: 'initializeProperty': is not a member of 'QtLineEditFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(175): note: see declaration of 'QtLineEditFactory'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(240): error C2039: 'echoMode': is not a member of 'QtLineEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(175): note: see declaration of 'QtLineEditFactory'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(255): error C2039: 'displayText': is not a member of 'QtLineEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(175): note: see declaration of 'QtLineEditFactory'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(270): error C2039: 'valueText': is not a member of 'QtLineEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(175): note: see declaration of 'QtLineEditFactory'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(285): error C2039: 'valueIcon': is not a member of 'QtLineEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(175): note: see declaration of 'QtLineEditFactory'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(300): error C2039: 'hasValue': is not a member of 'QtLineEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(175): note: see declaration of 'QtLineEditFactory'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(474): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access prot
ected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(474): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of no
n-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(479): error C2248: 'QtAbstractPropertyManager::valueIcon': cannot access pro
tected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(479): error C2352: 'QtAbstractPropertyManager::valueIcon': illegal call of n
on-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(484): error C2248: 'QtAbstractPropertyManager::createProperty': cannot acces
s protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(484): error C2352: 'QtAbstractPropertyManager::createProperty': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(489): error C2248: 'QtStringPropertyManager::valueText': cannot access prote
cted member declared in class 'QtStringPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(204): note: see
 declaration of 'QtStringPropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(179): note: see
 declaration of 'QtStringPropertyManager'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(489): error C2352: 'QtStringPropertyManager::valueText': illegal call of non
-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(204): note: see
 declaration of 'QtStringPropertyManager::valueText'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(494): error C2248: 'QtStringPropertyManager::displayText': cannot access pro
tected member declared in class 'QtStringPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(205): note: see
 declaration of 'QtStringPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(179): note: see
 declaration of 'QtStringPropertyManager'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(494): error C2352: 'QtStringPropertyManager::displayText': illegal call of n
on-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(205): note: see
 declaration of 'QtStringPropertyManager::displayText'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(499): error C2248: 'QtStringPropertyManager::initializeProperty': cannot acc
ess protected member declared in class 'QtStringPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(206): note: see
 declaration of 'QtStringPropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(179): note: see
 declaration of 'QtStringPropertyManager'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(499): error C2352: 'QtStringPropertyManager::initializeProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(206): note: see
 declaration of 'QtStringPropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(504): error C2248: 'QtStringPropertyManager::uninitializeProperty': cannot a
ccess protected member declared in class 'QtStringPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(207): note: see
 declaration of 'QtStringPropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(179): note: see
 declaration of 'QtStringPropertyManager'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(504): error C2352: 'QtStringPropertyManager::uninitializeProperty': illegal
call of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(207): note: see
 declaration of 'QtStringPropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(1133): error C2440: 'static_cast': cannot convert from 'QtLineEditFactory *'
 to 'QtStringPropertyManager *'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(1133): note: Types pointed to are unrelated; conversion requires reinterpret
_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtLineEditFactory.cpp(1136): error C2440: 'static_cast': cannot convert from 'QtLineEditFactory *'
 to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtLineEditFactory.cpp(1136): note: Types pointed to are unrelated; conversion requires reinterpret
_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtLocalePropertyManager.cpp
sipQtPropertyBrowserQtPointFPropertyManager.cpp
sipQtPropertyBrowserQtPointPropertyManager.cpp
sipQtPropertyBrowserQtProperty.cpp
sipQtPropertyBrowserQtRectFPropertyManager.cpp
sipQtPropertyBrowserQtRectPropertyManager.cpp
Generating Code...
Compiling...
sipQtPropertyBrowserQtScrollBarFactory.cpp
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(190): error C2039: 'createProperty': is not a member of 'QtScrollBarFactory
'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(102): note: see declaration of 'QtScrollBarFactory'

.\sipQtPropertyBrowserQtScrollBarFactory.cpp(206): error C2039: 'uninitializeProperty': is not a member of 'QtScrollBarF
actory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(102): note: see declaration of 'QtScrollBarFactory'

.\sipQtPropertyBrowserQtScrollBarFactory.cpp(224): error C2039: 'initializeProperty': is not a member of 'QtScrollBarFac
tory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(102): note: see declaration of 'QtScrollBarFactory'

.\sipQtPropertyBrowserQtScrollBarFactory.cpp(241): error C2039: 'echoMode': is not a member of 'QtScrollBarFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(102): note: see declaration of 'QtScrollBarFactory'

.\sipQtPropertyBrowserQtScrollBarFactory.cpp(256): error C2039: 'displayText': is not a member of 'QtScrollBarFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(102): note: see declaration of 'QtScrollBarFactory'

.\sipQtPropertyBrowserQtScrollBarFactory.cpp(271): error C2039: 'valueText': is not a member of 'QtScrollBarFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(102): note: see declaration of 'QtScrollBarFactory'

.\sipQtPropertyBrowserQtScrollBarFactory.cpp(286): error C2039: 'valueIcon': is not a member of 'QtScrollBarFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(102): note: see declaration of 'QtScrollBarFactory'

.\sipQtPropertyBrowserQtScrollBarFactory.cpp(301): error C2039: 'hasValue': is not a member of 'QtScrollBarFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(102): note: see declaration of 'QtScrollBarFactory'

.\sipQtPropertyBrowserQtScrollBarFactory.cpp(475): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access pro
tected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(475): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of n
on-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(480): error C2248: 'QtAbstractPropertyManager::valueIcon': cannot access pr
otected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(480): error C2352: 'QtAbstractPropertyManager::valueIcon': illegal call of
non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(485): error C2248: 'QtAbstractPropertyManager::displayText': cannot access
protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(485): error C2352: 'QtAbstractPropertyManager::displayText': illegal call o
f non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(490): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access pro
tected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(490): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call of n
on-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(495): error C2248: 'QtAbstractPropertyManager::createProperty': cannot acce
ss protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(495): error C2352: 'QtAbstractPropertyManager::createProperty': illegal cal
l of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(500): error C2248: 'QtIntPropertyManager::valueText': cannot access protect
ed member declared in class 'QtIntPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(99): note: see
declaration of 'QtIntPropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(73): note: see
declaration of 'QtIntPropertyManager'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(500): error C2352: 'QtIntPropertyManager::valueText': illegal call of non-s
tatic member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(99): note: see
declaration of 'QtIntPropertyManager::valueText'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(505): error C2248: 'QtIntPropertyManager::initializeProperty': cannot acces
s protected member declared in class 'QtIntPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(100): note: see
 declaration of 'QtIntPropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(73): note: see
declaration of 'QtIntPropertyManager'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(505): error C2352: 'QtIntPropertyManager::initializeProperty': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(100): note: see
 declaration of 'QtIntPropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(510): error C2248: 'QtIntPropertyManager::uninitializeProperty': cannot acc
ess protected member declared in class 'QtIntPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(101): note: see
 declaration of 'QtIntPropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(73): note: see
declaration of 'QtIntPropertyManager'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(510): error C2352: 'QtIntPropertyManager::uninitializeProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(101): note: see
 declaration of 'QtIntPropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(1168): error C2440: 'static_cast': cannot convert from 'QtScrollBarFactory
*' to 'QtIntPropertyManager *'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(1168): note: Types pointed to are unrelated; conversion requires reinterpre
t_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtScrollBarFactory
*' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtScrollBarFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires reinterpre
t_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtSizeFPropertyManager.cpp
sipQtPropertyBrowserQtSizePolicyPropertyManager.cpp
sipQtPropertyBrowserQtSizePropertyManager.cpp
sipQtPropertyBrowserQtSliderFactory.cpp
.\sipQtPropertyBrowserQtSliderFactory.cpp(190): error C2039: 'createProperty': is not a member of 'QtSliderFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(78): note: see declaration of 'QtSliderFactory'
.\sipQtPropertyBrowserQtSliderFactory.cpp(206): error C2039: 'uninitializeProperty': is not a member of 'QtSliderFactory
'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(78): note: see declaration of 'QtSliderFactory'
.\sipQtPropertyBrowserQtSliderFactory.cpp(224): error C2039: 'initializeProperty': is not a member of 'QtSliderFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(78): note: see declaration of 'QtSliderFactory'
.\sipQtPropertyBrowserQtSliderFactory.cpp(241): error C2039: 'echoMode': is not a member of 'QtSliderFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(78): note: see declaration of 'QtSliderFactory'
.\sipQtPropertyBrowserQtSliderFactory.cpp(256): error C2039: 'displayText': is not a member of 'QtSliderFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(78): note: see declaration of 'QtSliderFactory'
.\sipQtPropertyBrowserQtSliderFactory.cpp(271): error C2039: 'valueText': is not a member of 'QtSliderFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(78): note: see declaration of 'QtSliderFactory'
.\sipQtPropertyBrowserQtSliderFactory.cpp(286): error C2039: 'valueIcon': is not a member of 'QtSliderFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(78): note: see declaration of 'QtSliderFactory'
.\sipQtPropertyBrowserQtSliderFactory.cpp(301): error C2039: 'hasValue': is not a member of 'QtSliderFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(78): note: see declaration of 'QtSliderFactory'
.\sipQtPropertyBrowserQtSliderFactory.cpp(475): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access protec
ted member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtSliderFactory.cpp(475): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of non-
static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtSliderFactory.cpp(480): error C2248: 'QtAbstractPropertyManager::valueIcon': cannot access prote
cted member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtSliderFactory.cpp(480): error C2352: 'QtAbstractPropertyManager::valueIcon': illegal call of non
-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtSliderFactory.cpp(485): error C2248: 'QtAbstractPropertyManager::displayText': cannot access pro
tected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtSliderFactory.cpp(485): error C2352: 'QtAbstractPropertyManager::displayText': illegal call of n
on-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtSliderFactory.cpp(490): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access protec
ted member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtSliderFactory.cpp(490): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call of non-
static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtSliderFactory.cpp(495): error C2248: 'QtAbstractPropertyManager::createProperty': cannot access
protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtSliderFactory.cpp(495): error C2352: 'QtAbstractPropertyManager::createProperty': illegal call o
f non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtSliderFactory.cpp(500): error C2248: 'QtIntPropertyManager::valueText': cannot access protected
member declared in class 'QtIntPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(99): note: see
declaration of 'QtIntPropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(73): note: see
declaration of 'QtIntPropertyManager'
.\sipQtPropertyBrowserQtSliderFactory.cpp(500): error C2352: 'QtIntPropertyManager::valueText': illegal call of non-stat
ic member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(99): note: see
declaration of 'QtIntPropertyManager::valueText'
.\sipQtPropertyBrowserQtSliderFactory.cpp(505): error C2248: 'QtIntPropertyManager::initializeProperty': cannot access p
rotected member declared in class 'QtIntPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(100): note: see
 declaration of 'QtIntPropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(73): note: see
declaration of 'QtIntPropertyManager'
.\sipQtPropertyBrowserQtSliderFactory.cpp(505): error C2352: 'QtIntPropertyManager::initializeProperty': illegal call of
 non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(100): note: see
 declaration of 'QtIntPropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtSliderFactory.cpp(510): error C2248: 'QtIntPropertyManager::uninitializeProperty': cannot access
 protected member declared in class 'QtIntPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(101): note: see
 declaration of 'QtIntPropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(73): note: see
declaration of 'QtIntPropertyManager'
.\sipQtPropertyBrowserQtSliderFactory.cpp(510): error C2352: 'QtIntPropertyManager::uninitializeProperty': illegal call
of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(101): note: see
 declaration of 'QtIntPropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtSliderFactory.cpp(1168): error C2440: 'static_cast': cannot convert from 'QtSliderFactory *' to
'QtIntPropertyManager *'
.\sipQtPropertyBrowserQtSliderFactory.cpp(1168): note: Types pointed to are unrelated; conversion requires reinterpret_c
ast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtSliderFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtSliderFactory *' to
'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtSliderFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires reinterpret_c
ast, C-style cast or function-style cast
sipQtPropertyBrowserQtSpinBoxFactory.cpp
.\sipQtPropertyBrowserQtSpinBoxFactory.cpp(88): error C2440: 'static_cast': cannot convert from 'QtSpinBoxFactory *' to
'QtIntPropertyManager *'
.\sipQtPropertyBrowserQtSpinBoxFactory.cpp(88): note: Types pointed to are unrelated; conversion requires reinterpret_ca
st, C-style cast or function-style cast
.\sipQtPropertyBrowserQtSpinBoxFactory.cpp(91): error C2440: 'static_cast': cannot convert from 'QtSpinBoxFactory *' to
'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtSpinBoxFactory.cpp(91): note: Types pointed to are unrelated; conversion requires reinterpret_ca
st, C-style cast or function-style cast
sipQtPropertyBrowserQtStringPropertyManager.cpp
sipQtPropertyBrowserQtTimeEditFactory.cpp
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(193): error C2039: 'createProperty': is not a member of 'QtTimeEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(224): note: see declaration of 'QtTimeEditFactory'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(209): error C2039: 'uninitializeProperty': is not a member of 'QtTimeEditFac
tory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(224): note: see declaration of 'QtTimeEditFactory'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(227): error C2039: 'initializeProperty': is not a member of 'QtTimeEditFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(224): note: see declaration of 'QtTimeEditFactory'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(244): error C2039: 'echoMode': is not a member of 'QtTimeEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(224): note: see declaration of 'QtTimeEditFactory'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(259): error C2039: 'displayText': is not a member of 'QtTimeEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(224): note: see declaration of 'QtTimeEditFactory'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(274): error C2039: 'valueText': is not a member of 'QtTimeEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(224): note: see declaration of 'QtTimeEditFactory'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(289): error C2039: 'valueIcon': is not a member of 'QtTimeEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(224): note: see declaration of 'QtTimeEditFactory'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(304): error C2039: 'hasValue': is not a member of 'QtTimeEditFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qteditorfactory.h(224): note: see declaration of 'QtTimeEditFactory'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(478): error C2248: 'QtAbstractPropertyManager::hasValue': cannot access prot
ected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(478): error C2352: 'QtAbstractPropertyManager::hasValue': illegal call of no
n-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(138): note: see
 declaration of 'QtAbstractPropertyManager::hasValue'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(483): error C2248: 'QtAbstractPropertyManager::valueIcon': cannot access pro
tected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(483): error C2352: 'QtAbstractPropertyManager::valueIcon': illegal call of n
on-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(139): note: see
 declaration of 'QtAbstractPropertyManager::valueIcon'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(488): error C2248: 'QtAbstractPropertyManager::displayText': cannot access p
rotected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(488): error C2352: 'QtAbstractPropertyManager::displayText': illegal call of
 non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(493): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access prot
ected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(493): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call of no
n-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(498): error C2248: 'QtAbstractPropertyManager::createProperty': cannot acces
s protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(498): error C2352: 'QtAbstractPropertyManager::createProperty': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(145): note: see
 declaration of 'QtAbstractPropertyManager::createProperty'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(503): error C2248: 'QtTimePropertyManager::valueText': cannot access protect
ed member declared in class 'QtTimePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(261): note: see
 declaration of 'QtTimePropertyManager::valueText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(247): note: see
 declaration of 'QtTimePropertyManager'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(503): error C2352: 'QtTimePropertyManager::valueText': illegal call of non-s
tatic member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(261): note: see
 declaration of 'QtTimePropertyManager::valueText'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(508): error C2248: 'QtTimePropertyManager::initializeProperty': cannot acces
s protected member declared in class 'QtTimePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(262): note: see
 declaration of 'QtTimePropertyManager::initializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(247): note: see
 declaration of 'QtTimePropertyManager'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(508): error C2352: 'QtTimePropertyManager::initializeProperty': illegal call
 of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(262): note: see
 declaration of 'QtTimePropertyManager::initializeProperty'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(513): error C2248: 'QtTimePropertyManager::uninitializeProperty': cannot acc
ess protected member declared in class 'QtTimePropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(263): note: see
 declaration of 'QtTimePropertyManager::uninitializeProperty'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(247): note: see
 declaration of 'QtTimePropertyManager'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(513): error C2352: 'QtTimePropertyManager::uninitializeProperty': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertymanager.h(263): note: see
 declaration of 'QtTimePropertyManager::uninitializeProperty'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(1171): error C2440: 'static_cast': cannot convert from 'QtTimeEditFactory *'
 to 'QtTimePropertyManager *'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(1171): note: Types pointed to are unrelated; conversion requires reinterpret
_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(1174): error C2440: 'static_cast': cannot convert from 'QtTimeEditFactory *'
 to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtTimeEditFactory.cpp(1174): note: Types pointed to are unrelated; conversion requires reinterpret
_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtTimePropertyManager.cpp
sipQtPropertyBrowserQtTreePropertyBrowser.cpp
sipQtPropertyBrowserQtVariantEditorFactory.cpp
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(205): error C2039: 'createProperty': is not a member of 'QtVariantEdito
rFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(221): error C2039: 'uninitializeProperty': is not a member of 'QtVarian
tEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(239): error C2039: 'initializeProperty': is not a member of 'QtVariantE
ditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(256): error C2039: 'echoMode': is not a member of 'QtVariantEditorFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(271): error C2039: 'displayText': is not a member of 'QtVariantEditorFa
ctory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(286): error C2039: 'valueText': is not a member of 'QtVariantEditorFact
ory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(301): error C2039: 'valueIcon': is not a member of 'QtVariantEditorFact
ory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(316): error C2039: 'hasValue': is not a member of 'QtVariantEditorFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(451): error C2039: 'addProperty': is not a member of 'QtVariantEditorFa
ctory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(466): error C2039: 'isPropertyTypeSupported': is not a member of 'QtVar
iantEditorFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(481): error C2039: 'valueType': is not a member of 'QtVariantEditorFact
ory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(496): error C2039: 'attributes': is not a member of 'QtVariantEditorFac
tory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(511): error C2039: 'attributeType': is not a member of 'QtVariantEditor
Factory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(526): error C2039: 'value': is not a member of 'QtVariantEditorFactory'

..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(541): error C2039: 'attributeValue': is not a member of 'QtVariantEdito
rFactory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(557): error C2039: 'setValue': is not a member of 'QtVariantEditorFacto
ry'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(575): error C2039: 'setAttribute': is not a member of 'QtVariantEditorF
actory'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(165): note: see declaration of 'QtVariantEditorFa
ctory'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(631): error C2248: 'QtAbstractPropertyManager::displayText': cannot acc
ess protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(631): error C2352: 'QtAbstractPropertyManager::displayText': illegal ca
ll of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(141): note: see
 declaration of 'QtAbstractPropertyManager::displayText'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(636): error C2248: 'QtAbstractPropertyManager::echoMode': cannot access
 protected member declared in class 'QtAbstractPropertyManager'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(118): note: see
 declaration of 'QtAbstractPropertyManager'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(636): error C2352: 'QtAbstractPropertyManager::echoMode': illegal call
of non-static member function
d:\github\pyqtpropertybrowser-master\qt-solutions-qt-solutions\qtpropertybrowser\src\qtpropertybrowser.h(142): note: see
 declaration of 'QtAbstractPropertyManager::echoMode'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(641): error C2248: 'QtVariantPropertyManager::hasValue': cannot access
protected member declared in class 'QtVariantPropertyManager'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(112): note: see declaration of 'QtVariantProperty
Manager::hasValue'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(78): note: see declaration of 'QtVariantPropertyM
anager'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(641): error C2352: 'QtVariantPropertyManager::hasValue': illegal call o
f non-static member function
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(112): note: see declaration of 'QtVariantProperty
Manager::hasValue'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(646): error C2248: 'QtVariantPropertyManager::valueText': cannot access
 protected member declared in class 'QtVariantPropertyManager'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(113): note: see declaration of 'QtVariantProperty
Manager::valueText'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(78): note: see declaration of 'QtVariantPropertyM
anager'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(646): error C2352: 'QtVariantPropertyManager::valueText': illegal call
of non-static member function
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(113): note: see declaration of 'QtVariantProperty
Manager::valueText'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(651): error C2248: 'QtVariantPropertyManager::valueIcon': cannot access
 protected member declared in class 'QtVariantPropertyManager'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(114): note: see declaration of 'QtVariantProperty
Manager::valueIcon'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(78): note: see declaration of 'QtVariantPropertyM
anager'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(651): error C2352: 'QtVariantPropertyManager::valueIcon': illegal call
of non-static member function
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(114): note: see declaration of 'QtVariantProperty
Manager::valueIcon'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(656): error C2248: 'QtVariantPropertyManager::initializeProperty': cann
ot access protected member declared in class 'QtVariantPropertyManager'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(115): note: see declaration of 'QtVariantProperty
Manager::initializeProperty'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(78): note: see declaration of 'QtVariantPropertyM
anager'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(656): error C2352: 'QtVariantPropertyManager::initializeProperty': ille
gal call of non-static member function
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(115): note: see declaration of 'QtVariantProperty
Manager::initializeProperty'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(661): error C2248: 'QtVariantPropertyManager::uninitializeProperty': ca
nnot access protected member declared in class 'QtVariantPropertyManager'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(116): note: see declaration of 'QtVariantProperty
Manager::uninitializeProperty'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(78): note: see declaration of 'QtVariantPropertyM
anager'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(661): error C2352: 'QtVariantPropertyManager::uninitializeProperty': il
legal call of non-static member function
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(116): note: see declaration of 'QtVariantProperty
Manager::uninitializeProperty'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(666): error C2248: 'QtVariantPropertyManager::createProperty': cannot a
ccess protected member declared in class 'QtVariantPropertyManager'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(117): note: see declaration of 'QtVariantProperty
Manager::createProperty'
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(78): note: see declaration of 'QtVariantPropertyM
anager'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(666): error C2352: 'QtVariantPropertyManager::createProperty': illegal
call of non-static member function
..\qt-solutions-qt-solutions\qtpropertybrowser\src\qtvariantproperty.h(117): note: see declaration of 'QtVariantProperty
Manager::createProperty'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(1324): error C2440: 'static_cast': cannot convert from 'QtVariantEditor
Factory *' to 'QtVariantPropertyManager *'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(1324): note: Types pointed to are unrelated; conversion requires reinte
rpret_cast, C-style cast or function-style cast
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(1327): error C2440: 'static_cast': cannot convert from 'QtVariantEditor
Factory *' to 'QtAbstractPropertyManager *'
.\sipQtPropertyBrowserQtVariantEditorFactory.cpp(1327): note: Types pointed to are unrelated; conversion requires reinte
rpret_cast, C-style cast or function-style cast
sipQtPropertyBrowserQtVariantProperty.cpp
sipQtPropertyBrowserQtVariantPropertyManager.cpp
Generating Code...
NMAKE : fatal error U1077: '"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\BIN\cl.EXE"' : return code '0x2'
Stop.
NMAKE : fatal error U1077: '"C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\BIN\nmake.exe"' : return code '0x2'
Stop.
