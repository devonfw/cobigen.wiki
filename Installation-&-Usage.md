## Eclipse Plug-In Installation

1. Download the latest release from https://github.com/oasp/tools-cobigen/releases

Once installed, a new menu entry named "CobiGen" will show up in the _Package Explorer's_ context menu. In the sub menu. In the sub menu there will the _Generate..._ command, which will start the generation wizard of CobiGen. For now, this may be greyed out.

2. Checkout your project's templates folder or use the current templates released with CobiGen (https://github.com/oasp/tools-cobigen/tree/master/cobigen-templates)

Dependent on your context configuration menu entry _Generate..._ may be greyed out or not. See TODO for more information about the context configuration or TODO for troubleshooting.

## Usage

Selecting the menu entry _Generate..._ the generation wizard will be opened:

![CobiGen Generation Wizard (Page 1)](https://github.com/oasp/tools-cobigen/blob/master/cobigen-wiki/images/generate_wizard_page1.png)

The left side of the wizard shows all available increments, which can be selected to be generated. Increments are a container like concept encompassing multiple files to be generated, which should result in a semantically closed generation output.
On the right side of the wizard all files, which might be effected by the generation. Dependent on the increment selection on the left side, potenially effected files will be shown on the right side. The type of modification of each file will be encoded into following color scheme if the files are selected for generation:

* **green:** files, which are currently non-existent in the file system. These files will be created during generation
* **yellow:** files, which are currently existent in the file system and which are configured to be merged with generated contents.
* **red:** files, which are currently existent in the file system. These files will be overwritten if manually selected.
* **no color:** files, which are currently existent in the file system. Additionally files, which were unselected and thus will be ignored during generation.

Selecting an increment on the left side will initialize the selection of all shown files to be generated on the right side, whereas green and yellow categorized files will be selected intially. A manual modification of the pre-selection can be performed by switching to the customization tree using the _Customize_ button on the right lower corner.

Unsing the _Finish_ button, the generation will be performed.


