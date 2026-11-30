---
published: true
title: "  ㄴ Identify feature"
---

# What is Identify?

## Identify
{: .left-bar-title}

Identify lets you review the OSS information the scanner detected and correct it.

The fields you can change are OSS Name, OSS Version, License, Download location, Comment, and Exclude.    
Copyright stays the Scanned value, so Identify cannot change it.

Source and Binary results are stored by path. Dependency results are stored by purl.     
When you analyze the same project again, the Identified information saved for that path or purl appears.    
If the new analysis has a different Scanned value, it is not applied automatically.     
- See [When you analyze again](#rescan) for how to handle that.    


<div class="note">You cannot Identify while an analysis is queued or running, or when the project is archived.</div>

### Values you save
{: #fields .under-bar-title}

| Column | What to enter |
|:-------|:--------------|
| OSS Name | The OSS name you actually used. |
| OSS Version | The version you can confirm from a repository tag. |
| License | The license you confirmed. Separate several licenses with commas. A change in order alone is not treated as a change. |
| Download location | A URL where the source code can be downloaded. |
| Comment | A comment you can leave as a note. |
| Exclude | When checked, that row is left out of the FOSSLight Report. Same as **Exclude from the report** on the file card. |
| Copyright | Copyright keeps the Scanned value, so it cannot be changed. |

If you press **Save** without editing, the cell stays the Scanned value.    
If you clear the cell and save, the value is stored as cleared.

Saving the previous Scanned value again, or pressing **Reset**, removes the Identified mark and returns the row to Scanned.

If two or more OSS are detected on one path, each OSS is shown separately.


### Status
{: .under-bar-title}

The status is whether the value on screen is the same as the Scanned value. Hover the dot to read the status.

| Status | Dot | Meaning |
|:-------|:----|:--------|
| Scanned | Blue | The value on screen is the same as this analysis result. |
| Identified | Yellow | A saved value is in effect. The file card shows an Identified or Scanned tag. |
| Partly identified | Half yellow | Folders only. Some of the files with OSS below that folder are Identified, and that folder has no folder rule. |
| No dot | | A file with no OSS. It does not receive a folder rule. |

If the folder has a folder rule, or every file with OSS below it is Identified, the folder dot is yellow.

The info icon beside a Path or Purl means Identified information is saved for that path or package. Hover it and it reads Identified.


## How to use Identify
{: .left-bar-title}

On a finished project, review the result and save the OSS information you need to correct.

### 1. Open the result screen
{: .specific-title}

- On the project page, click the Dependency, Source, or Binary count.     
- Source and Binary find files by path. Dependency finds packages by purl.    
- When you move between the path-based Source and Binary tabs, the path and filters you were using stay in place.

![project_summary](images/7_fl_ss_v2_summary.png){: .styled-image}

- Dependency is stored by purl, not by path.    
- The same purl in several manifests is still one identification per purl.    
- There is no folder rule.    

A **Dependency badge** is one of Direct, Transitive, or Root package.     
It is separate from the Identified value and cannot be changed.

- **By dep.**: shows the dependency relationship from the packages under Direct.     
- **All dep.**: shows each package only once. Either view stores the same purl.

### 2. Find the rows to change
{: .specific-title}

1. **Only with OSS** shows only files where OSS was detected. Turn it off to show files with no detection. A folder rule does not apply to a file with no detection.
2. Click a folder to list the folders and files directly under it. Press **All files** to see further down.
3. A search under a column matches part of the cell and ignores case. When several columns are searched together, only rows that match every search remain.
4. **Copyright** shows the copyrights of the selected path with how often each one appears, and you can copy them.

![oss_table](images/7_fl_ss_v2_oss_table.png){: .styled-image}

### 3-1. Change one file or package
{: .specific-title}

Click one file (Source or Binary) or one package (Dependency).

1. Edit the values on the OSS card. The fields are the same as [Values you save](#fields). For License, type in the cell or choose from the list with **...** on the right.
2. Check **Exclude from the report** to leave the row out of the report.
3. Press **Save**. The screen opens again and the status changes.

![file_oss](images/7_fl_ss_v2_file.png){: .styled-image}

**Code** highlights the matched lines. An Identified value is not matched again.

**Reset** on the card clears an Identified value saved on that card and returns the Scanned value. It turns on only when that card's checkbox is selected.     
See [Reset](#identify-reset).

Selecting a package shows the same OSS fields plus **Depends on** and **Required by**, so you can see the dependency relationship.

### 3-2. Change several rows at once
{: .specific-title}

Use this to put the same change on several files or packages.

1. In the OSS table, select the checkbox of each row to change. The checkbox in the header selects every row on that page.
2. Press **Edit**.
3. Check only the fields to change and enter the values. Fields you leave unchecked stay as they are on every selected row.
4. To clear a value, check that field and leave it empty. For Exclude, choose **Exclude** (leave the row out of the report) or **Include** (keep the row in the report).
5. Press **Change**. The change is saved immediately on every selected row.

If the table value matches this analysis result, the status is Scanned. If the saved value differs, the status is Identified.

![edit_oss](images/7_fl_ss_v2_edit.png){: .styled-image}

### 3-3. Folder rule
{: .specific-title}

Use this to apply the same OSS information to the files under one folder. Dependency has no folder rule.

1. On the Source or Binary tab, select the folder with **By folder**.
2. Edit the folder row in the table and save it. That row is marked **folder rule**.
3. Paths below it that already have OSS receive this value and are marked **inherited**.

<div class="note">A file with no OSS, and a Dependency package, do not receive the rule.</div>

The rule is applied in this order.

1. The value you see first is the Scanned value from this analysis.
2. If a folder above also has a rule, only the closest folder rule applies. Rules are not merged.
3. A value saved directly on a file row wins. That row is not marked inherited.

To remove a rule, save the previous Scanned value on that folder row again, or press **Reset**. When every rule on the folders below is removed, the rule from the folder above shows again.

A folder rule remains after another analysis. A change in one file's scanner value does not put the folder rule itself in the reanalysis warning. Only a value saved directly on a file row is checked in [When you analyze again](#rescan).



### 4. Choose a license from the list
{: .specific-title}

On the OSS table and the file card, press **...** directly. In Bulk Edit, **...** on the License field opens after you check that field.

1. Type in **Filter the list** to shorten the list.
2. Select one or more licenses. A license that is not in the list can be typed in the License field.
3. Press **Apply**. The selected licenses go into the cell. Then save with **Save** or **Change**.

![license_picker](images/7_fl_ss_v2_license.png){: .styled-image}


### 5. Restore a saved value
{: #identify-reset .specific-title}

This clears an Identified value saved directly on a row and returns that row to the Scanned value from this analysis.

In the OSS table, select the row to restore. On a file card or a Dependency card, select that card's checkbox. **Reset** turns on only when that row has a value saved directly on it.

![reset](images/7_fl_ss_v2_reset.png){: .styled-image}

| No. | Name | Description |
|:---:|:-----|:------------|
| 1 | **Row selection** | The row to restore. Selecting it turns **Reset** on. |
| 2 | **Reset** | Opens the confirmation dialog. |

![reset_dialog](images/7_fl_ss_v2_reset_dialog.png){: .styled-image}

| No. | Name | Description |
|:---:|:-----|:------------|
| 1 | **Comparison** | Yellow is the current Identified value. Gray is the Scanned value it will return to. |
| 2 | **Cancel** | Leaves the value unchanged. |
| 3 | **Reset** | Clears the saved value and changes the status to Scanned. |

Scanned rows selected along with it stay as they are. If there are unsaved edits, you are asked first whether to discard them.

Resetting a folder row restores that rule and the paths below it that were using the rule. If a folder above has a rule, that value applies again. A row that only inherited a rule is reset from that folder row.

A row that was not applied after reanalysis is handled in the comparison dialog.

### 6. Download the report and upload it to Hub
{: .specific-title}

**FOSSLight Report** on the project page is the file to upload in Hub Identification. The Download icon on the project list also downloads it.

The file name is **fosslight_report_YYMMDD_{part of the UUID}.xlsx**.

- If an Identified value is in effect, the report includes that value.
- If there is no Identified value yet, the report is the Scanned result as it is.
- A row with Exclude checked is left out of the report.

If you restore every saved value to the previous Scanned value and no saved record remains, later downloads are the scanner result again.

Upload the file during [FOSSLight Hub Identification](https://fosslight.org/hub-guide-en/tutorial/1_project/2_Identification/).

![project_summary](images/7_fl_ss_v2_summary.png){: .styled-image}


## When you analyze again
{: #rescan .left-bar-title}

When you analyze the same project again, a file with the same path and a package with the same purl show the Identified value you saved.

That value is applied automatically only when the Scanned values for name, version, license, Download location, Comment, and Exclude all match the previous analysis. If any of them differ, the screen shows the new scanner value and a warning appears above the table.

![held_back](images/7_fl_ss_v2_held.png){: .styled-image}

| No. | Name | Description |
|:---:|:-----|:------------|
| 1 | **Warning** | How many identifications were not applied after reanalysis. The text is `재분석 후 N건의 Identified 값이 적용되지 않았습니다. Scanned 값이 이전과 달라졌습니다.` |
| 2 | **해당 항목 보기** | Opens only the rows that were not applied. The text changes to `적용되지 않은 N건만 표시하고 있습니다.` and the button becomes **전체 목록 보기**. |
| 3 | **Warning icon** | The icon in front of OSS Name. Compare the previous Scanned value, the new Scanned value, and the Identified value. Until you handle it here, the saved value for that row is not applied. |

![held_back_dialog](images/7_fl_ss_v2_held_dialog.png){: .styled-image}

The dialog title is `적용되지 않은 Identify 결과`. A new Scanned value that changed is shown in bold. The Identified time and the author are shown underneath.

1. To use the new scan, press **새 Scanned 값 적용**. The saved Identified value is cleared and the new scanner value is used.
2. To keep the saved value, press **Identified 값 적용**. That value is placed back on top of the new scanner value, and later comparisons use this scanner value as the baseline.
3. **닫기** leaves the values as they are. The warning and the icon remain.

A record whose path or purl is not in this analysis does not appear in the list and is not included in the warning count. If the same path or purl appears in a later analysis, that record comes back.

If you analyze only Source, only Binary, or only Dependency again, the screen shows that analysis. Saved values for a kind this analysis did not cover stay as they are. Analyzing only Source again still keeps the values saved for Dependency. A folder rule is not cleared by this warning, and it keeps applying to paths below it that have OSS.
