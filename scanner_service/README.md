---
sort: 2
published: true
title: 🚩FOSSLight Scanner Service 
---

# (LGE Only) FOSSLight Scanner Service 

## Overview
{: .left-bar-title}

The web service analyzes Source, Binary, and Dependency with [FOSSLight Scanner](https://fosslight.org/fosslight-guide-en/scanner/). Results are produced as a [FOSSLight Report](https://fosslight.org/hub-guide-en/learn/2_fosslight_report.html).

- URL : [http://fs.lge.com](http://fs.lge.com)
- Supported items
    - [FOSSLight Source Scanner](https://fosslight.org/fosslight-guide-en/scanner/2_source.html)
    - [FOSSLight Binary Scanner](https://fosslight.org/fosslight-guide-en/scanner/3_binary.html)
    - [FOSSLight Dependency Scanner](https://fosslight.org/fosslight-guide-en/scanner/1_dependency.html)
        - Supported package managers : npm, pypi, maven, pub, go, nuget, cargo, swift, carthage
        - Other package managers are still being verified.
- Not supported
    - [FOSSLight Android Scanner](https://fosslight.org/fosslight-guide-en/android/)
    - [FOSSLight Yocto Scanner](https://fosslight.org/fosslight-guide-en/yocto/)


## How to use
{: .left-bar-title}

### Login
{: .specific-title}

Enter your AD account ID and password at [http://fs.lge.com](http://fs.lge.com).

![log-in](images/7_fl_ss_login.png){: .styled-image}

### Create a Project
{: .specific-title}

1. Click **New Project** in the upper right to create a project.

![New Project](images/7_fl_ss_newproject.png){: .styled-image}

2. Enter the fields below in **Create a Project**.

![Creat a Project](images/7_fl_ss_create_project.png){: .styled-image}

#### Project
{: .under-bar-title}

- **Name** : Project name.
- **Inputs** : Information required to run the analysis.
- **View Permission** :
    - **Public**: Anyone can view the project.
    - **Private**: Only users with permission can view it.

#### Inputs
{: .under-bar-title}

Select a source to analyze.

- **Upload files** : Compress the files into one archive and upload it.
- **Download URLs** : An address that can be fetched with wget or git clone.

<div class="note">Uploads can be up to 3GB.</div>

Public repository (**Public**)    
Example)    
- wget : `github.com/LGE-OSS/example/archive/refs/tags/v1.0.0.zip`
- git clone : `github.com/LGE-OSS/example`

Private repository (**Private Git**)

- **http://** or **https://** : User name and PAT.
- **ssh://** : Copy the ssh key shown on the screen and register it in the private git repository.

<div class="note">Use a PAT instead of ssh for github and bitbucket.</div>

![ssh](images/7_fl_ss_ssh.png){: .styled-image}

#### Pipeline
{: .under-bar-title}

- **Scan_all** : Analyzes Source, Binary, and Dependency.
- **Source** : Analyzes source code only.
- **Binary** : Analyzes binary only.
- **Dependency** : Analyzes dependency only.

#### Pipeline options
{: .under-bar-title}

`Optional`.

- **Analyze dependencies recursively**
    - Finds manifests in subdirectories as well as the top directory, and analyzes their dependencies.
    - Select **Enable recursive analysis**.
- **Package Manager Environment**
    - Analyzes with a specific package manager version.
    - Choose a language or package manager, then select a version.


### Analysis Result
{: .specific-title}

When an analysis finishes, click each analysis count on the project page to open the result.     
Review the detections in the tree on the left and the OSS table on the right, then Identify them.

[**Identify**](identify.md) updates the scanner result with the confirmed OSS name, version, license, Download location, Comment, and Exclude information.       

If you analyze the same project again, the same Path (Source, Binary) or the same purl (Dependency) shows the Identified information instead of the scan result.     

Only a Creator or an Editor with permission to edit can use Identify.

<div class="note">You cannot edit while an analysis is running or the project is archived.</div>

![analysis_result](images/7_fl_ss_v2_summary.png){: .styled-image}

1. **Dependency** : Number of detected packages. The number opens the Dependency tree.
2. **Source** : Number of source files with OSS. The number opens the Source file tree.
3. **Binary** : Number of binary files. The number opens the Binary file tree.
4. **FOSSLight Report** : A report you can upload in the Identification step of FOSSLight Hub. If Identify was used, the report includes the edited information. Otherwise it is the scanned result.
5. **AI** : You can check the summary, risk, and recommended actions.    
6. **LOG** : You can check the run log for each analysis.
7. **Files** : The analyzed files and folders. An item opens the file tree. Dependency packages are not in this list. Check them from 1.

#### Result screen
{: .specific-title}

- Clicking each analysis count at the top of the project opens the screen below.     
- The tabs above switch among Dependency, Source, Binary, and Source + Binary.     
- When you move between the path-based Source and Binary tabs, the path and filters you were looking at stay in place.    

![source_explorer](images/7_fl_ss_v2_source.png){: .styled-image}

1. **Result tabs**
    - Dependency, Source, Binary, and Source + Binary.
    - The counts are the number of packages, source files with OSS, binaries, and Source plus Binary together.
    - A tab whose count is 0 cannot be selected.
2. **Filter by name** : Keeps loaded items whose name contains the text you entered.
3. **Only with OSS** : On the Source and Binary trees, shows only files that have OSS. Turn it off to see files where no OSS was detected.
4. **Collapse / expand** : Collapses or expands the whole tree.
5. **Status dot** : Blue is Scanned, yellow is Identified, and a half-yellow dot is Partly identified. Hover the dot to read the status.
6. **Folder count** : How many files in the folder have OSS.
7. **Licenses**
    - Licenses found below the selected folder.
    - Shown as a bar and chips. The order is Copyleft, Proprietary, Unclassified, Weak Copyleft, Permissive, Proprietary Free.
8. **License chip**
    - Click a license chip to see the paths that have that license.
    - The count opens the list of files with that license.
    - When there are too many kinds, expand the list with **+ more**.
9. **Edit** : Bulk Edit, which changes the checked rows at once.
10. **Save** : Saves the edited values.
11. **By folder / All files** : By folder shows the folders and files directly under the folder selected in the tree. All files shows every file on that path.
12. **Identified only** : Shows only items changed with Identify.

#### OSS Table
{: #oss-table .under-bar-title}

- A search inside a column matches part of the cell and ignores case.
- When several columns are searched together, only rows that match every search remain.

![oss_table](images/7_fl_ss_v2_oss_table.png){: .styled-image}

1. **Row selection** : The checkbox in the header selects every row on the current page.
2. **Path** : The path where the file is located.
3. **OSS Name** : Open Source Software name.
4. **OSS Version** : Open Source Software version.
5. **License** : You can select a license from the list with the **...** button. Several licenses are stored separated by commas.
6. **Download location** : URL where the OSS source code can be downloaded.
7. **Copyright**
    - Shown as the Scanned value. Identify cannot change it.
    - Hover the cell to see every copyright. When there are three or more lines, click to copy them.
8. **Exclude** : When checked, that row is written as Exclude in the FOSSLight Report.
9. **Comment** : A note left on that OSS.
10. **folder rule**
    - With Identify, you can apply the same information to a whole folder.
    - A value saved directly on a file takes priority over the folder rule.
    - If a folder rule from a parent path applies, the row is marked **inherited**.
    - A file with no OSS does not receive it.
11. **Identified icon**
    - Shows that the row has been identified.
    - **Identified only** at the top of the OSS table lists only those rows.

#### Copyright Tab
{: .under-bar-title}

![copyright](images/7_fl_ss_v2_copyright.png){: .styled-image}

1. **Copyright** : The menu for checking copyrights.
2. **Copy** : Copies every copyright shown on the screen.
3. **Search** : Keeps items that contain the text you entered.
4. **Count** : How many files that copyright was detected in. Click the copyright to keep only those items.
5. **Page size** : How many copyrights one page shows.

#### Dependency Tree
{: .under-bar-title}

![dependency_tree](images/7_fl_ss_v2_dependency.png){: .styled-image}

1. **By dep. / All dep.**
    - By dep.: shows the dependency relationship from the packages under Direct.
    - All dep.: lists packages without their dependency relationship, and shows each package only once.
2. **Direct** : Direct packages. The tree below shows their transitive dependencies.
3. **Package count** : How many packages are under that tree.
4. **Licenses** : Licenses of the selected group. Same as 7 on the result screen.
5. **License chip** : Same as 8 on the result screen.

#### Dependency OSS Table
{: .under-bar-title}

![dependency_table](images/7_fl_ss_v2_dependency_table.png){: .styled-image}

1. **Row selection** : Selects rows.
2. **Purl** : Package URL. On a later analysis, the same purl keeps the Identified information.
3. **OSS Name** : Same as the [OSS Table](#oss-table).
4. **OSS Version** : Same as the [OSS Table](#oss-table).
5. **License** : Same as the [OSS Table](#oss-table).
6. **Download Location** : Same as the [OSS Table](#oss-table).
7. **Copyright** : Same as the [OSS Table](#oss-table).
8. **Exclude** : Same as the [OSS Table](#oss-table).
9. **Identified only** : Same as 12 on the result screen. Keeps rows whose status is Identified.
10. **Relationship badge** : One of Direct, Transitive, or Root package.
11. **Info icon** : That package has been identified.

#### File card
{: .under-bar-title}

- For Source and Binary, the card shows the OSS information together with Code, where you can check the evidence the scanner used.
- For Dependency, the card shows the OSS information together with **Depends on** and **Required by**, so you can see that package's dependency relationships.

![file_oss](images/7_fl_ss_v2_file.png){: .styled-image}

1. **Full viewer** : Opens the file details.
2. **Download** : Downloads that file.
3. **Identified / Scanned**
    - Identified: the value was changed with Identify.
    - Scanned: the value is still the scanner result.
4. **OSS name** : Open Source Software name.
5. **Version** : Open Source Software version.
6. **License** : **...** on the right opens the license list, where you select the license you used.
7. **Download location** : URL where the OSS source code can be downloaded.
8. **Comment** : A note left on this item.
9. **Copyright** : The scanned value. Identify does not change it.
10. **Exclude from the report** : When checked, that OSS is written as Exclude in the FOSSLight Report.
11. **Save** : Saves the values edited on the card.
12. **Code** : The evidence the scanner used for the detected OSS information.
