![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAA7gAAAFvCAIAAADv//CyAAAR0klEQVR4nO3dQZLjxhFAUU6Er+WF1jqRT+ATaa2FD9aeCMqMMTtFgkChkJn13sphTZNAESh8FtHsf3x9fd0AAID/94+rNwAAADISygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQygAAEBDKAAAQEMoAABAQys/++PPH9//z99++5m8JAAAXEsp/Cfv4+39VzAAAi1g9lF/38Yt/r5gBAHpbOpQ/reSnn9XKAACNrRvKRyr58QhaGQCgq0VD+XglPx5HKwMAtLRoKA+klQEAWloxlEctJwMA0NiKoTycRWUAgH6WC2XLyQAAbLFcKAMAwBZCeQx3XwAANLNWKLvvAgCAjdYKZQAA2EgoD+PuCwCAThYKZfddAACw3UKhDAAA2wnlkdx9AQDQxkKh/DNh3X0BAMBGC4UyAABsJ5QHc/cFAEAPa4Wyuy8AANhorVCeY/Ki8pb0t8gNAPApoVzPjkXxx48oZgCAjZYL5Tl3X5y0qHx8yxUzAMBGy4VyRWeUvV86BAB4bcVQrrWofN6m3h9ZLgMAhFYM5WkO3ucw5ws65DIAQGjRUJ78PXE7Vpcnf42dOzEAAJ4sGsq3K1r59m7h9trveLa0DADwq3VD+XbF3x/J/+dOLC0DANwtHcq3XxZQ8yfsNFoZAOAmlB8U86+0MgCAUH6W

IN-AIVOT / Jussi Korpela / Tutkimusinsinööri 15.12.2015

1. **ATTK Matlab data structure**

Every result file should contain the following (meta) data structures:

INFO

SEGMENT

Additionally result files can contain a variable number of result data structures such as:

ERP

HRV

BRS

BPV

  1. Data structure description
    1. INFO

Metadata structure that contains subject or measurement related information.

| **Field** | **Type** | **Size** | **Description** |
| --- | --- | --- | --- |
| .<anyname> | string | not restricted | Subject or measurement related text metadata. Could be e.g. sex, subject group, ...
Field name can be anything that Matlab accepts. |
| .<anyname> | numeric | [1, 1] | Subject or measurement related numeric metadata. Could be e.g. age, subject number, ...
Field name can be anything that Matlab accepts. |

    1. FACTORS

Metadata structure that contains calculation segment related information. Examples of this kind of information would be measurement block, workload, etc.

| **Field** | **Type** | **Size** | **Description** |
| --- | --- | --- | --- |
| .labels | cell of strings | [1, s] | Classifier variable names |
| .units | cell of strings | [1, s] | Classifier variable measurement units |
| .data | cell of strings / numerics | [m, s] | Classifier variable values
dim1: time (calculation segments)
dim2: variable |

    1. Result variable with no sublevels

Result data structure for data variables with no sublevels. Single channel measurements and measurements that provide only onle signal typically produce data variables that fit into this simple data structure.

Examples include ECG, plethysmograph and breathing measurements and their result variablse HRV, BRS, BPV. However, if one decides to measure e.g. ECG from several channels, the results might need to be stored in a more complex result data structure. See section .1.4.

      1. <var>

| **Field** | **Type** | **Size** | **Description** |
| --- | --- | --- | --- |
| .labels | cell of strings | [1, p] | Data variable names |
| .units | cell of strings | [1, p] | Data variable measurement units |
| .data | numeric | [m, p] | Data variable values
dim1: time (calculation segments)
dim2: variable |
| .parameters | struct | [1,1] | Calculation parameters in struct form.Field names and content not specified. |
| .sublevels | struct | [1,1] | See next section |

      2. <var>.sublevels

| **Field** | **Type** | **Size** | **Value** | **Description** |
| --- | --- | --- | --- | --- |
| .n | integer | [1,1] | 0 | Number of sublevels in the result variable <var>.
In result variables of type "sublevel 0" this value should be 0. |

    1. Result variable with 1 sublevel

Result data structure for data variables that have one sublevel. This data structure is typically used for variables of multichannel measurements, where there exists one variable value per one channel.

Examples include EEG and ERP measurements and their result data structures EEG and ERP.

      1. <var>

| **Field** | **Type** | **Size** | **Description** |
| --- | --- | --- | --- |
| .labels | cell of strings | [1, p] | Data variable names |
| .units | cell of strings | [1, p] | Data variable measurement units |
| .parameters | struct | [1,1] | Calculation parameters in struct form.Field names and content not specified. |
| .sublevels | struct | [1,1] | See next section |
| .<sublevel> | struct | [1,1] | Sublevel data (e.g. ERP.Fz) |

      2. <var>.<sublevel>

| **Field** | **Type** | **Size** | **Description** |
| --- | --- | --- | --- |
| .data | numeric | [m, p] | Data variable valuesdim1: time (calculation segments)
dim2: variable |

      3. <var>.sublevels

| **Field** | **Type** | **Size** | **Value** | **Description** |
| --- | --- | --- | --- | --- |
| .n | integer | [1,1] | 1 | Number of sublevels in the result variable <var>.
In result variables of type "sublevel 1" this value should be 1. |
| .labels | cell of strings | [1, 1] | any string | Sublevel nameIn result variables of type "sublevel 1" this value should be a single string (e.g. 'channel'). |

    1. Result variable with k sublevels

In some rare cases a result variable with several sublevels might be needed. This section describes the result variable structure in such case.

Note that currently the functions used in manipulating data structures do not support result variables with 2 or more sublevels. This is just an option that might be implemented in future.

      1. <var>

| **Field** | **Type** | **Size** | **Description** |
| --- | --- | --- | --- |
| .labels | cell of strings | [1, p] | Data variable names |
| .units | cell of strings | [1, p] | Data variable measurement units |
| .parameters | struct | [1,1] | Calculation parameters in struct form.Field names and content not specified. |
| .sublevels | struct | [1,1] | See next section |
| .<sublevel> | struct | [1,1] | Sublevel data.Sublevels will be nested e.g. <var>.<sub1>.<sub2>.<sub3>.data |

      2. <var>.<sub1>.<sub2>.<sub3>. ...

| **Field** | **Type** | **Size** | **Description** |
| --- | --- | --- | --- |
| .data | numeric | [m, p] | Data variable valuesdim1: time (calculation segments)
dim2: variable |

      3. <var>.sublevels

| **Field** | **Type** | **Size** | **Value range** | **Description** |
| --- | --- | --- | --- | --- |
| .n | integer | [1,1] | [0,1,2,...] | Number of sublevels in the result variable <var>. |
| .labels | cell of strings | [1, <var>.sublevels.n] | any string | Sublevel name(s)
In this case k different sublevel names needs to be specified. |

  1. Matlab functions

Function documentation for these functions can be found in [utils](smb://hkifs2/attk/Private/Methods/Code/matlab/utils/doc/htmldoc/index.html) (directory "utils\attk\_data\_struct").

    1. dataexport.m

Batch converts several identical format result files into one data array. Used in exporting study results into array form.

    1. data2array.m

Converts a whole result file with data structures into array form. Note that sublevel 0 and sublevel 1 result variable structures should not be converted into the same array. See function documentation for details.

    1. datacat0.m and datacat1.m

Convert result variable structures into array form. Own m-file for each result variable type.
