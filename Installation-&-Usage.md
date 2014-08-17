## Eclipse Plug-In Installation

1. Download the latest release from https://github.com/oasp/tools-cobigen/releases

Once installed, a new menu entry named "CobiGen" will show up in the _Package Explorer's_ context menu. In the sub menu. In the sub menu there will the _Generate..._ command, which will start the generation wizard of CobiGen. For now, this may be greyed out.

2. Checkout your project's templates folder or use the current templates released with CobiGen (https://github.com/oasp/tools-cobigen/tree/master/cobigen-templates)

Dependent on your context configuration menu entry _Generate..._ may be greyed out or not. See TODO for more information about the context configuration or TODO for troubleshooting.

## Usage

Selecting the menu entry _Generate..._ the generation wizard will be opened:

TODO generation wizard picture

The left side of the wizard shows all available increments, which can be selected to be generated. Increments are a container like concept encompassing multiple files to be generated, which should result in a semantically closed generation output.
On the right side of the wizard all files, which might be effected by the generation. Dependent on the increment selection on the left side, potenially effected files will be shown on the right side.

uf der rechten Seite werden die potentiell zu generierenden Dateien angezeigt. Je nach Auswahl links, werden die potentiell zu generierenden Dateien auf der rechten Seite angezeigt. Farblich unterlegte Ordner und Dateien sind dabei derzeit für die Generierung ausgewählt.
