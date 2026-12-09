HerE "[Output]/Debug" directory used for debugging and demonstrating CD root path.


CD ROOT/Autorun.inf	: Autorun inf
CD ROOT/CDRun.exe	: Register CDLauncher.DLL and then run About.hta
CD ROOT/About.hta	: Load About.htm in channelmode fullscreen
CD ROOT/About.htm	: About content
CD ROOT/Viewer/CDLauncher.dll	: Helper object who launch CDViewer.exe from About.htm
CD ROOT/Viewer/CDViewer.exe	: Main program who launched by CDRun.exe or About.htm using CDLauncher.DLL


Autorun.inf
	: default setting is "open = CDRun.exe /autorun"

CDRun.exe [/autorun]
	no parameter : Launch Viewer/CDViewer.exe
	"/autorun"   : Register CD Path, CDLauncher.dll and then Launch About.hta

CDLauncher.dll
	ICDViewer : class name is "CDLauncher.CDViewer"
	HRESULT ICDViewer::Run() will retrive CD Path and launch CDViewer.exe

CDViewer.exe
	register related components and create mutex name "MAROTECH CDVIEWER"



caution: If this program is not run automatically, execute "Run.bat".