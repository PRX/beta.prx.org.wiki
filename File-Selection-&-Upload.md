# Upload

File uploads are primarily handled by various aspects of the `prx.upload` module. The upload flow uses promises to allow for asynchronous operations in a number of ways, including a **file picker** and **drag and drop** targets. Behind the scenes, [EvaporateJS](https://github.com/TTLabs/EvaporateJS) handles the data transfer to S3, and offers *multipart resumable uploads*.

## Basic Usage

In its most basic form, the upload handler will take a reference to a [`File` object](https://developer.mozilla.org/en-US/docs/Web/API/File) and begin to transfer the file using `evaporate.add()`.

This is a simple matter of injecting the `Upload` service into your controller, and calling the `upload()` function with the `File` you'd like to send.

```
.controller('MyUploadCtrl', function (Upload) {
  var upload = Upload.upload(aFile);
}
```

This will return an object that properties pertaining to the upload, such as the original `file`, a `guid`, the file `type`, upload `progress`.

Once an upload has been created, you can call `cancel()` to stop the transfer.

### Upload ID

The `Upload` service maintains a mapping of uploads and the GUID's assigned to them. If you need a convenient way of keeping track of one or more uploads, and you can hold on to it's GUID, and then ask the service for the upload it belongs to using `getUpload()`.

# File Selection

Uploading a file will generally be the result of a user selecting a file or files from their local machine. For consistency across the app, the `prx.upload.filepicker` module provides a service called `PRXFilePicker` which handles much of the heavy lifting.

`PRXFilePicker` presents a modal UI that supports a growing number of features: drag-and-drop, native file picker, multiple file selection, and file type whitelisting. The `PRXFilePicker` should be used whenever possible. The file picker does not inherently support uploading, but can be used in conjunction with the `Upload` service to build a complete workflow.

## Usage

From a user's perspective, there are any number of ways that the file picker could be triggered. The most common ways would be a button or a drag-and-drop target area. In both cases, the modal UI will be presented to the user. File selection is a single-stage process. Whether the file is being dropped onto the modal or being selected from a native file picker, as soon as the user action is completed it will passed to the file handler (i.e. the files are not staged and then confirmed). The user also has the option of closing the modal without selecting any files. The file 

The function used to display the modal returns a promise, which makes it easy to define how the selected files will get handled. In many cases it makes sense to immediately begin uploading the file(s), but the file picker could be used to stage files before uploading, load a file into a sound or image editor, etc.

A simple example of selecting files for upload would look like this:

```
.controller('MyUploadCtrl', function (PRXFilePicker, Upload) {
  PRXFilePicker.selectFiles().then(function(files) {
    angular.forEach(files, function (file) {
      Upload.upload(file);
    });
  });
}
```

### Options

The `selectFiles()` function takes two optional arguments: `accept` and `multiple`. 

`accept` takes an enumerated type value that represents classes of file types. They include `PRXFilePicker.mediaTypes.image`, `PRXFilePicker.mediaTypes.audio`, and ``PRXFilePicker.mediaTypes.multimedia`. When This option is set, the service will set the necessary properties on any native file pickers that are displayed, and performs validation on files that are dropped onto the UI.

`multiple` is a boolean that determines if the file picker should allow multiple files. This value gets forwarded to native file pickers, and enforced the limit on any files that are passed to the file handler (all files except the first are discarded if the value is `false`).

## Window Drop Target

There is special-case file selector that is bound to the `dragover` event on the app's `<body>` element. It is mainly intended to allow a user to begin the story creation process from anywhere. In some cases it is disabled, which can be done by calling `preventDefault()` on the `dragOver` event on `$scope`.