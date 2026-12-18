# Change Log

## [Unreleased]
### Changed
- fix truncated file template options in German and Spanish

## 4.2.0
### Added
- ability to open the editor in fullscreen mode

### Changed
- support moodle v5.3
- no longer supports Moodle v4.4 and earlier
- preserve uploaded file names for assignments

## 4.1.0
### Added
- support for editing assignments without submissions
- support for comments on submitted files with notifications
- support for mobile device detection

### Changed
- Moodle 4.1 is no longer supported
- refactored core logic for creating, editing, updating, and deleting submissions and assignments

## 3.0.0
### Added
- allow users to upload files from their device
- add the ability to edit templates for docx, pptx, and xlsx files
- allow students to edit or fill out pdf forms depending on the template type

### Changed
- forbid pdf files editing by users lacking required capabilities
- trim overlong file names

## 2.2.0
### Changed
- replace docxf with pdf as a form template

## 2.1.0
### Changed
- disable scrolling page to editor
- document, spreadsheet and presentation in the assignment

## 2.0.0
### Added
- disable plugins
- macro launch

### Changed
- converting oform to pdf (since document server v8.0)

## 1.0.0
### Added
- ONLYOFFICE document submission type as a form template (docxf)
- Filling form for submission (oform)
