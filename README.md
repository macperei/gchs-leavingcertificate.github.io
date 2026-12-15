# Gloria Convent High School -- Leaving Certificate Generator

A browser-based tool for preparing and printing Leaving Certificates for
**Gloria Convent High School, Byculla -- Secondary Section**.

The application is a standalone HTML page. It reads student details from
an Excel/CSV export, lets the operator review and edit certificate
fields, previews the certificate, and prints the original and/or
duplicate copy.

## 1. What the application does

-   Imports student records from `.xlsx`, `.csv`, `.tsv`, or `.txt`
    files.
-   Matches spreadsheet columns to certificate fields and allows the
    operator to correct the mapping.
-   Finds a student using the G.R. number, or selects multiple students
    for batch printing.
-   Provides editable certificate fields and common values that can be
    applied when a student's spreadsheet cell is blank.
-   Shows a live certificate preview.
-   Prints a full certificate, prints a duplicate copy only, or saves
    duplicate copies as a PDF.
-   Can use a shared Google Sheets-backed serial register so multiple
    operators draw serial numbers from one central sequence.
-   Remembers application settings in the browser's local storage.

## 2. Files and services

The application has two parts:

1.  **Frontend:** `Gloria_Convent_LC_Generator_Duplicate_Only.html`\
    This is the page opened by staff and can be hosted as a static
    website, for example with GitHub Pages.

2.  **Shared serial-number service:** a Google Apps Script web app
    connected to a Google Sheet.\
    The HTML page calls this service to read the next serial number,
    reserve numbers for a full-certificate print job, and return numbers
    if the print job is cancelled or PDF preparation fails.

The student spreadsheet is selected by the operator when using the
application. It is not automatically fetched from the serial-register
spreadsheet.

## 3. Requirements

-   A current browser. Chrome or Edge is recommended for `.xlsx`
    imports.
-   The student data file in `.xlsx`, `.csv`, `.tsv`, or `.txt` format.
-   Internet access when using the shared serial register.
-   Permission to access the deployed Google Apps Script web app.
-   A printer or PDF printer configured in the browser for printing.

If `.xlsx` import is not supported by the browser, save the Excel
workbook as `.csv` and import that file instead. Legacy `.xls` files
should first be opened in Excel and saved as `.xlsx` or `.csv`.

## 4. How to use the application

### Step 1 -- Load student data

1.  Open the application webpage.
2.  Under **Student data**, choose the student Excel/CSV file or drag it
    into the upload area.
3.  The first row of the file must contain the column headings.
4.  If the application displays **Check column matching**, review the
    detected matches and correct any incorrect field-to-column mapping.

The application reads the selected file in the browser. Keep the
original student-data file safe and make corrections in the source
spreadsheet when appropriate.

### Step 2 -- Select student(s)

Choose one of the two selection modes:

-   **One student:** enter the student's G.R. number and select
    **Fill**.
-   **Several students:** search by G.R. number or name, tick the
    required students, or use the G.R.-number entry box to tick a list
    of records.

For a batch, verify the selected names and count before printing.

### Step 3 -- Review certificate details

-   Check the certificate preview carefully.
-   Review the serial number shown by the application.
-   Enter or adjust common certificate values in the relevant fields.
    These common values are used when the corresponding student row has
    no value.
-   Correct individual fields where needed.
-   Confirm dates, spelling, standard, reason for leaving, progress,
    conduct, and remarks before printing.

### Step 4 -- Choose the print mode

Under **Print**, select one of the following:

#### Full certificate

Prints the original certificate. The application reserves a new serial
number for each selected student from the shared register. If the
duplicate-copy setting is set to print with the certificate, the
duplicate page is included in the same print job.

#### Print Duplicate only

Prints only the duplicate copy for the selected student(s). It uses the
student's existing certificate details and serial number. **It does not
reserve or consume a new serial number.** Use this when a duplicate copy
needs to be reprinted without issuing a new original certificate.

#### Save duplicates as PDF

Use the duplicate PDF button to create a PDF containing duplicate copies
for the selected student(s). This does not reserve new serial numbers.

For a full-certificate print job, the duplicate-copy dropdown controls
whether the duplicate is printed with the certificate, saved as a PDF,
or not generated.

### Step 5 -- Print and confirm

1.  Select the appropriate print mode and click the main print button.
2.  Check the browser print dialog. Select the correct printer, paper
    size, orientation, scale, and margins as required.
3.  Complete or cancel the print dialog.
4.  For full-certificate jobs using the shared serial register, the
    application asks the operator to confirm whether the certificates
    printed successfully:
    -   Choose **Yes --- printed successfully** if the certificates were
        printed.
    -   Choose **No --- cancelled / not printed** if the print job was
        cancelled or did not print.

The browser cannot reliably tell whether paper actually came out of the
printer. The operator's confirmation is therefore important to keep the
shared serial register accurate.

## 5. Shared serial-number workflow

When **Use the shared school serial register** is enabled, the
application communicates with the Google Apps Script web app.

The intended flow for a full-certificate job is:

1.  The application requests the next serial number from the service.
2.  Before printing, it reserves one serial number per selected student.
3.  The allocated numbers are used in the certificate pages.
4.  If PDF preparation fails before printing, or the operator confirms
    that printing was cancelled, the application attempts to return the
    reserved numbers to the shared register.
5.  If the operator confirms successful printing, the reserved numbers
    remain consumed.

The service is designed to coordinate number allocation across
operators. Do not manually change the next serial number in the
spreadsheet while print jobs are in progress; another operator may
already have reserved numbers.

**Important:** A browser print dialog closing does not prove that
printing succeeded. Always answer the confirmation prompt accurately. If
the browser closes unexpectedly or the operator cannot confirm the
outcome, check the register and printed records before attempting
another issue.

Duplicate-only printing does not allocate a new serial number.

## 6. Paper size and alignment

Open **Paper size and alignment** to adjust:

-   Paper size (A4, A5, or custom)
-   Print size percentage
-   Paper width and height for custom paper
-   Left and right margins
-   Horizontal and vertical movement

Make a test print on plain paper and compare it with the certificate
stationery before printing official copies. Browser print settings can
also affect the final alignment; avoid applying a second scaling
adjustment unintentionally.

## 7. Hosting with GitHub Pages

1.  Create or open the GitHub repository for the school application.
2.  Add the HTML file to the repository.
3.  For the simplest GitHub Pages setup, rename the HTML file to
    `index.html` and place it in the publishing folder (usually the
    repository root).
4.  In the repository, open **Settings → Pages**.
5.  Choose the appropriate branch and folder, then save.
6.  Wait for GitHub Pages to publish the site and open the generated
    Pages address.
7.  Test student import, preview, serial-register access, printing, and
    duplicate-only printing before staff use it.

GitHub Pages hosts the frontend only. The Google Apps Script and Google
Sheet remain separate services.

## 8. Configuration and maintenance

### Serial service settings

The HTML contains the Apps Script web-app URL and an API key constant
used for reserve/release requests. These values must match the deployed
Apps Script configuration.

If the Apps Script deployment URL changes, update the URL in the HTML
and publish the updated file. If the API key changes, update both the
Apps Script configuration and the HTML constant.

**Security note:** GitHub Pages serves the HTML publicly. Any API key
embedded in the HTML is visible to anyone who can view the page source.
It must not be treated as a secret or as strong authentication. Restrict
access to the website and/or move authorization checks to a trusted
backend if the serial service needs stronger protection. Do not put
private credentials or sensitive student data in the HTML source.

### Browser settings

The application stores configuration in the browser's local storage.
Settings such as print mode, layout, and other preferences may therefore
differ between computers or browser profiles. Clearing browser data may
reset those preferences.

### Student data

Keep a controlled, current source spreadsheet. Check the imported
records and field mapping before generating official certificates. Avoid
leaving student-data files on shared or public computers.

## 9. Important checks before issuing certificates

-   Confirm the correct student and G.R. number.
-   Confirm the certificate date and all student details.
-   Check the serial number and the selected print mode.
-   For batch printing, verify the selected students and the number of
    pages.
-   Test paper alignment before using official stationery.
-   Use **Print Duplicate only** for a duplicate reprint; it does not
    create a new serial number.
-   Confirm the print outcome when prompted after a full-certificate
    print job.
-   Reconcile the serial register and physical certificates if a print
    job is interrupted or its outcome is uncertain.

## 10. Troubleshooting

  -----------------------------------------------------------------------
  Issue                               What to check
  ----------------------------------- -----------------------------------
  Student file does not load          Confirm the file is `.xlsx`,
                                      `.csv`, `.tsv`, or `.txt`; check
                                      that the first row contains column
                                      headings. Try saving the workbook
                                      as `.csv`.

  Fields show incorrect data          Open **Check column matching** and
                                      map each certificate field to the
                                      correct spreadsheet column.

  Student cannot be found             Check the G.R. number in the source
                                      spreadsheet and ensure the correct
                                      file was loaded.

  Shared serial register is           Check internet connectivity, the
  unavailable                         Apps Script deployment URL, web-app
                                      access settings, and the Apps
                                      Script deployment status.

  Serial number is not reserved       Check that the configured API key
                                      matches the Apps Script
                                      configuration and that the service
                                      is reachable.

  Print alignment is incorrect        Check the application's paper
                                      size/alignment settings and the
                                      browser print dialog's paper,
                                      scale, and margin settings. Test on
                                      plain paper.

  Duplicate-only print does not show  Re-select the correct student(s),
  the expected student                verify the loaded student data, and
                                      check the preview before printing.

  Settings differ on another computer Browser local-storage settings are
                                      local to each browser profile;
                                      configure that computer separately.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

**Application:** Gloria Convent High School -- Leaving Certificate
Generator\
**Frontend file:** `Gloria_Convent_LC_Generator_Duplicate_Only.html`
