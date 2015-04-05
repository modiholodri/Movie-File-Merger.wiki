### Simple Build ###

Do following to compile MFM for the first time and set up the basic environment...

- Open the Movie File Merger solution from SharpDevelop.
- Change the build configuration to Debug.
- Run MFM and close it.
- Copy the files from Installation Folder\MFM Program in the Debug or Release folder.
- Copy the MFM Collections Folder at the same level as the Debug or Release folder.
- Run MFM again...

### Release Build ###

Do following to make a MFM release...

##### In SharpDevelop... #####

- Open the Movie File Merger solution with SharpDevelop.
- Change the build configuration to Release.
- Update the version in AssemblyInfo.cs.
- Update the year in the About tab.
- Run MFM and close SharpDevelop.

##### Build the Installer... #####

- Copy the Movie File Merger.exe from the Release folder in the Installation Folder/MFM Program folder.
- Update the short instructions
- Update the version in Inno Setup
- Update the year in Inno Setup
- Generate the MFMSetup.exe with Inno Setup.
- Test that MFM Setup can be installed and that all the data are Ok.
- Commit all changes

Note: MFM will also create a MFM Private Folder at the same level as the Debug or Release folders, so don't run MFM in the Installation Folder.