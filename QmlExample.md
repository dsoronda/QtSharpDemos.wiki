This is preview result of Paint demo

~~~csharp
// Load QML file as Application window
public class QQmlApplicationEngineDemo {
	const string MainQml = @"media\QML\main.qml";
	public QQmlApplicationEngineDemo() {
		var QmlEngine = new QQmlApplicationEngine(MainQml);
	}
}
~~~

[main.qml](https://github.com/dsoronda/QtSharpDemos/blob/master/source/QtSharpDemos/media/QML/main.qml)

[[media/QmlExample.png]]
