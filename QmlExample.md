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

[main.qml](QtSharpDemos/tree/master/source/QtSharpDemos/media/QML/main.md)

[[media/QmlExample.png]]
