This document describes the why, what, and how of SCT's "Quality Control Report" (QC Report) feature. 

## 1.0 Introduction

### 1.1 Motivation ('Why?')

SCT is often used to process large datasets containing hundreds of subjects and spinal scans. Due to the nature of SCT (automatic processing, deep learning models, etc.) as well as the nature of the data (MRI scans where the patient may move, there may be visual artifacts, etc.), then **manual verification** of the results is crucial. 

Manual verification can be a very "needle in a haystack" type of problem. Say, for example, a user is processing a dataset of 300+ subjects. If SCT outputs high quality results for 295 of those subjects, but 5 subjects require manual intervention, it can be extremely time consuming to find those faulty subjects if the results need to be checked one by one.

### 1.2 Overview ('What?')

Because of this problem, QC Reports were created as a way to quickly iterate through hundreds of subjects, to view representative images of each subject's results, and to mark "passing/failing" subjects where necessary.

QC Reports consist of two main parts:

1. An interactive web framework that displays results in the browser (via a single table + an image viewer).
2. The subject-specific images/metadata used to populate the table.

The web framework is mostly static; it consists of a handful of HTML/JS/CSS files that get duplicated to the output folder whenever a new QC report is created. On the other hand, the images/metadata are created on the fly within the `spinalcordtoolbox` Python package, then inserted into the QC folder to populate the report.

## 2.0 An in-depth look ('How?')

### 2.1 Generating reports

![Untitled drawing](https://github.com/user-attachments/assets/308c05d2-1de4-4428-810f-0ca5e9581fa7)

Users will typically create a QC report by supplying the `-qc` argument to one of SCT's command line scripts. Doing so will trigger the following process:

- Relevant output data will be passed to a QC function responsible for generating the report.
- The QC function will then create the necessary parts:
    - Output data is converted into QC images (using Python image processing libraries such as `numpy`, `matplotlib`, etc.) and written to the output QC folder.
    - Metadata is written to a `.json` file within the output QC folder.
    - QC assets (HTML/JS/CSS) are copied to the output QC folder.
    - The template `index.html` file gets "refreshed" (i.e. all `.json` entries get hardcoded into the `index.html` file)
- If the `-qc` option is run on an existing output folder, the above process stays the same; the "refresh" function will populate the table regardless of whether there is 1 or 300 sets of images/metadata written to disk.
    - This is what allows the QC Report feature to be used on a full dataset; the user simply points the `-qc` flag at a single directory.

Once the QC report is generated, the user is instructed to open the `index.html` file in their browser.

### 2.2 The QC Report itself

![Untitled drawing(1)](https://github.com/user-attachments/assets/4871edcd-93b0-4c0c-992d-1e2f71876274)

The general workflow of using the QC report is as follows:

- Put your left hand on the left home row (index on `F`) and your right hand on the arrow keys.
    - Press down to view the first entry. Evaluate the QC image, pressing the right arrow to toggle the red overlay to compare/contrast. 
    - Depending on the quality of the image, press `F` to toggle through QC states ("Pass/Fail/Artifact").
    - Press down to view the next entry, and repeat.
- When finished, you can export the results using the export buttons.


## 3.0 Pros and cons

### 3.1 Pros

In short, the QC report has a number of useful qualities:

1. Straightforward to generate when processing hundreds of subjects in parallel.
2. Quick keyboard navigation, allowing fast QC of a large number of subjects.
3. Large, pixel accurate display of the QC image.
4. Easy A/B comparison of input/output images.
5. Can be shared between colleagues (either via the export buttons, or via simply zipping up the entire QC folder will all of the assets)
6. On-disk files are somewhat easy to reason with.

## Cons

1. **Browser-based JS**
    - Because we are relying on browser-based JS, we cannot really interact with the user's filesystem beyond file pickers. 
    - This means that we can't easily read or store state, causing us to rely on some awkward patterns (e.g. hardcoding the `.json` metadata into `index.html`, having awkward "export all" and "import all" buttons to preserve state).
    - Users also cannot easily modify the QC report itself (e.g. removing entries).
    - Until recently, we didn't even take advantage of localstorage to preserve state. At least we do that now!
2. **Fixed layout**
    - Because of how we wrote the QC HTML, many of the elements are fixed in size/location. This results in all sorts of quirkiness:
    - Currently we generate the `.png` to fit the QC report (~1000px wide), rather than the other way around. For large QCs, this can mean a huge image expanding way below the bottom edge of the viewport. 
    - Modifying the columns can result in visual glitches, as the table is fixed in size and can only fit so many columns.
    - Using a smaller viewport (mobile phone, half-screen browser window) is completely out of the question.
3. **Limitations of A/B image comparison**
    - By only being able to display 2 identically-sized, toggled images, we lack the capabilities to display more advanced QC reports. 
    - Students have floated ideas of e.g. tables of metrics, more than 2 images, etc. but they're always pushed to the backburner.
4. **Lack of automated testing**
    - QC reports are manually checked prior to each release, which is a bit cumbersome and error-prone.