---
published: true
title: "  ㄴ Identify feature"
---

# What is Identify?

## Identify
{: .left-bar-title}

- FOSSLight Scanner shows the open source analysis result. Detection results, especially Source analysis, can include OSS that was not actually used, or an item identified as a different OSS. **Identify lets you correct that to the OSS information that was actually used.**
- The fields you can change are OSS Name, OSS Version, License, Download location, Comment, and Exclude.    
    - Copyright keeps the Scanned value, so it cannot be changed.    
- Source and Binary results are stored with the path as the key. Dependency results are stored with purl as the key.     
- When you analyze the same project again, the Identified information saved for that path or purl appears.    
    - If the new analysis has a different Scanned value, it is not applied automatically.     
    - See [When you analyze again](#rescan) for how that case is handled.    

<div class="note">You cannot Identify while an analysis is queued or running, or when the project is archived.</div>

### What to enter for each column
{: #fields .under-bar-title}

| Column | What to enter |
|:-------|:--------------|
| OSS Name | The OSS name you actually used. |
| OSS Version | The version you can confirm from a repository tag. |
| License | The license you confirmed. Separate several licenses with commas. A change in order alone is not treated as a change. |
| Download location | A URL where the source code can be downloaded. |
| Comment | A comment you can leave as a note. |
| Exclude | When checked, that row is written as Exclude in the FOSSLight Report. |
| Copyright | Copyright keeps the Scanned value, so it cannot be changed. |

- If you press **Save** without editing, the cell stays the Scanned value. If you clear the cell and save, the value is stored as cleared.
- Saving the previous Scanned value again, or pressing **Reset**, removes the Identified mark and returns the row to Scanned.
- If two or more OSS are detected on one path, each OSS is shown separately.    


### Status
{: .under-bar-title}

The status is whether the value on screen is the same as the Scanned value. Hover the dot to read the status.

- **Scanned** : A blue dot. The value on screen is the same as this analysis result.
- **Identified** : A yellow dot. A saved value is in effect. The file card shows an Identified or Scanned tag.
- **Partly identified**
    - A half-yellow dot.
    - Folders only. Some of the files with OSS below that folder are Identified, and that folder has no Folder rule.
- **No status dot** : A file with no OSS. It does not receive a Folder rule.



- If the folder has a Folder rule, or every file with OSS below it is Identified, the folder dot is yellow.
- The `Identified` icon beside a Path or Purl means Identified information is saved for that path or package. 


## How to use Identify
{: .left-bar-title}

On a finished project, review the result and save the corrected OSS information.

### 1. Go to the result screen
{: .specific-title}

- On the project page, click the Dependency, Source, or Binary count.     
- Source and Binary find files by path. Dependency finds packages by purl.    
- When you move between the path-based Source and Binary tabs, the path and filters currently applied on the screen stay in place.

![Result counts](images/identify_open_results.png){: .styled-image}

The red boxes are the counts that open the result screen. Click the Dependency, Source, or Binary number.

### 2. Find the OSS to change
{: .specific-title}

1. (Source and Binary tabs only) Turn on **Only with OSS** to show only files where OSS was detected. Turn it off to show files with no detection. A Folder rule does not apply to a file with no detection.
2. Click a folder to list the folders and files directly under it. Press **All files** to see further down.
3. A search under a column matches part of the cell and ignores case. When several columns are searched together, only rows that match every search remain.

- On the Dependency tab, selecting a package shows the same OSS fields plus **Depends on** and **Required by**, so you can see how the packages depend on each other.

![Find OSS](images/identify_find_oss.png){: .styled-image}

**Only with OSS**, a folder in the tree, **All files**, and the column search boxes are what you use in this step.

![Dependencies](images/identify_dependency.png){: .styled-image}

Selecting a package shows what it depends on under **Depends on**, and what depends on it under **Required by**.

### 3-1. Change one file or package
{: .specific-title}

Click one file (Source or Binary) or one package (Dependency).

1. Edit the values on the OSS card. The fields are the same as [What to enter for each column](#fields). For License, type it in the cell or choose it from the list with **...** on the right.
2. If the OSS is not used, check **Exclude from the report**.
3. Press **Save**. The screen opens again and the status changes.

![File card](images/identify_file_card.png){: .styled-image}

Edit the values on the card. **...** next to License opens the list. To leave the OSS out of the report, check **Exclude from the report** and press **Save**. Copyright cannot be changed.

- **Code** highlights the matched lines based on the Scanned information. 
- An Identified value is not matched again.

- **Reset** on the card clears an Identified value saved on that card and returns the Scanned value. Reset turns on only when that card's checkbox is selected.     
- It works the same way as [Reset](#identify-reset).


### 3-2. Change several rows at once
{: .specific-title}

Use this when you want to change several files or packages to the same information at once.

1. In the OSS table, select the checkbox of each row to change. The checkbox in the header can select every row on that page.
2. Press **Edit**.
3. Check the fields to change and enter the values. Fields you leave unchecked stay as they are on every selected row.
4. To clear a value, check that field and leave it empty. For Exclude, choose **Exclude** (exclude all) or **Include** (clear every exclude).
5. Press **Change**. The change is saved immediately on every selected row.

![Select rows](images/identify_bulk_select.png){: .styled-image}

Checking the rows to change turns **Edit** on.

![Bulk edit](images/identify_bulk_dialog.png){: .styled-image}

Check only the fields to change. Choose a license with **...**, and choose **Exclude** or **Include**. **Change** saves the values on every selected row immediately.

### 3-3. Folder rule
{: .specific-title}

Use this to apply the same OSS information to every file under one folder. Dependency has no Folder rule.

1. On the Source or Binary tab, find the folder you want the Folder rule to apply to.
2. Enter the values on that folder row and save. The **Folder rule** is then applied to that folder.
3. Paths below it that have OSS change to those values and are marked **inherited**.

<div class="note">A file with no OSS, and a Dependency package, do not receive the rule.</div>

![Folder rule](images/identify_folder_rule.png){: .styled-image}

Enter the values on the folder row and press **Save**. That row is marked **folder rule**.

![inherited](images/identify_folder_inherited.png){: .styled-image}

Paths with OSS below that folder receive the same values and are marked **inherited**. A value saved directly on a file row is not marked inherited.

#### Folder rule priority

1. The value you see first is the Scanned information from the latest analysis.
2. If a folder above also has a rule, only the nearest parent Folder rule applies. Rules are not merged.
3. A value saved directly on a file row wins. That row is not marked inherited.

- To remove a rule, save the previous Scanned value on that folder row again, or press **Reset**. When every rule on the folders below is removed, the Folder rule from the folder above shows again.
- A Folder rule remains after another analysis. 
- A change in one file's scanner value does not put the Folder rule itself in the reanalysis warning. Only a value saved directly on a file row is checked in [When you analyze again](#rescan).



### 3-4. How to change a license
{: .specific-title}

On the OSS table and the file card, press **...** directly.    
- In Bulk Edit, **...** opens only after you select the checkbox on the License field.

1. Type in **Filter the list** to search.
2. Select one or more licenses. A license that is not in the list can be typed in the License field.
3. Press **Apply**. The selected licenses go into the cell.
4. Then save with **Save** or **Change**.

![License list](images/identify_license.png){: .styled-image}


### 4. How to restore an Identified value
{: #identify-reset .specific-title}

- This clears a saved Identified value and returns the row to the Scanned value.

In the OSS table, select the row to restore. On a file card or a Dependency card, select that card's checkbox. **Reset** turns on only when that row has a value saved directly on it.

![Reset button](images/identify_reset.png){: .styled-image}

1. **Row selection** : Selecting an Identified row turns the **Reset** button on.    
2. **Reset** : Opens a popup so you can return the row to the Scanned information.

![Reset comparison](images/identify_reset_dialog.png){: .styled-image}

1. **Comparison** : Yellow is the current Identified value. Gray is the Scanned value it will return to.
2. **Cancel** : Closes the popup without restoring the value.
3. **Reset** : Returns the row to the Scanned value shown in the comparison, and the status becomes Scanned.


- A Scanned row selected along with it is not changed, because there is nothing to restore.    
- Resetting a folder row restores that rule and the paths below it that were using the rule.
- If a folder above has a rule, that value applies again. 

### 5. Upload the report to FOSSLight Hub
{: .specific-title}

- **FOSSLight Report**, which you can download on the screen, is an open source analysis report you can upload in the [FOSSLight Hub Identification](https://fosslight.org/hub-guide-en/tutorial/1_project/2_Identification/) step.
- The file reflects the Identified information applied to the Scanned result. The file name is **fosslight_report_YYMMDD_{first 8 characters of the UUID}.xlsx**.

![FOSSLight Report](images/identify_report.png){: .styled-image}


### When you analyze again
{: #rescan .left-bar-title}

- When you analyze the same project again, a file with the same path and a package with the same purl show the Identified value you saved.

- That value is applied automatically only when the Scanned values for OSS Name, OSS Version, License, Download location, Comment, and Exclude all match the previous analysis.     
    - **If any of them differ, the new Scanned value is shown and a warning appears above the table.**

![Reanalysis warning](images/identify_held.png){: .styled-image}

1. **Warning**
    - How many identifications were not applied after reanalysis.     
        - `새로운 스캔 결과로 인해 재분석 후 N건의 Identified 정보가 적용되지 않았습니다.`
2. **해당 항목 보기**
    - Opens only the rows that were not applied.
        - The text changes to `적용되지 않은 N건만 표시하고 있습니다.` and the button becomes **전체 목록 보기**.
3. **Warning icon**
    - The icon in front of OSS Name.
    - Compare the previous Scanned value, the new Scanned value, and the Identified value.
    - Until you handle it here, the saved value for that row is not applied.

![Reanalysis comparison](images/identify_held_dialog.png){: .styled-image}

#### Choose which value to use after reanalysis
When you analyze the same project again and the scanner result differs from the previous analysis, a warning appears.
In the `적용되지 않은 Identify 결과` dialog, you choose whether to use this scan or keep the Identified value.
- Scanned value: the result the scanner analyzed. A value that changed in the new scan is shown in bold.
- Identified value: the value you edited and saved. Under the comparison, you can see who saved it and when.

##### Which button should I press?
- **새 Scanned 적용**: Use this scan. The Identified value that was applied is deleted.
- **기존 Identified 적용**:
    - Apply the Identified value you entered.
    - The next reanalysis checks for changes against this scan.

##### What stays after reanalysis?
- **A file or package that is not in this scan**
    - A path or purl from a past analysis that is missing from this one is not included in the warning count.
    - The record is not deleted. It appears again when the same path or purl comes back.
- **A saved value for a kind this analysis did not cover**
    - If you analyze only one of Source, Binary, or Dependency again, the screen shows only that result.
    - For example, analyzing only Source again still keeps the Identified information for Dependency, but it does not appear as an analysis result.
