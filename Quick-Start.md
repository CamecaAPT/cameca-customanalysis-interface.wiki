This guide will walk you through getting started creating your first custom analysis for CAMECA AP Suite. By the end of this guide, you should have a functional extension that can be loaded into AP Suite. To keep it very simple, we will be implementing a simple ion count analysis that will display a table containing the outputs of each ions.

### Required software setup
1. Ensure that either AP Suite 6.3.0+ or IVAS 6.3.0+ are installed and licensed. See [www.atomprobe.com](https://www.atomprobe.com/keyaptlinks/apsuite6) for download or contact CAMECA for more assistance if necessary.
2. Ensure that Visual Studio 2022 is installed.  Download at [visualstudio.microsoft.com](https://visualstudio.microsoft.com/vs/community/). Community edition is free and sufficient for extension development. During installation, ensure that the ".NET desktop development" workload is installed.

### Install templates

