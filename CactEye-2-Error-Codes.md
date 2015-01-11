# Introduction

The CactEye 2 mod's code base was redesigned in such a way to make it easier for any plugin developer to troubleshoot problems, should CactEye ever experience a problem or become incompatible with future versions of KSP. It does this by being rather verbose in the log files, and this document details the CactEye error codes and what they mean.

There are two basic types of errors that CactEye will throw: Exceptions and Errors.

Exceptions, such as a NullReferenceExceptions, happens when KSP/CactEye have nothing tangible to do with an error situation, and the system call stack begins to "unwind." These are common when CactEye runs on an incompatible version of KSP, in which Squad has made changes to the KSP API.

Errors are conditions which CactEye is design to specifically look for and attempt to correct. 

All Exceptions and Errors will be written to the KSP.log file when detected. CactEye will always identify it's log entries with the prefix "CactEye 2:"

## Exceptions

### Exception 1
_**"Was not able to create the Telescope Control Menu object. You should try re-installing CactEye2 and ensure that old versions of CactEye are deleted."**_

This is due to an error in bring up the CactEye menu when right clicking on the CactEye Optics module. This exception can be thrown for several reasons. 

1. CactEye is running on an incompatible version of KSP, such as a future release in which Squad has made changes to the KSP API.

2. CactEye was not properly upgraded. When upgrading to a new version, the CactEye folder should be deleted.

### Exception 2
_**"Was not able to create the camera object."**_

This is an exception that should never be seen. If this is seen, then there is a very serious problem with the CactEye code base, and CactEye would be in need of an update. It is possible to see this on an incompatible version of KSP, such as a future release, but this is unlikely.

It is much more likely that if this exception is seen, then it's because changes were made to the CactEye camera object in the code, and proper testing was not performed to verify the functionality of the code.

### Exception 3
_**"Was not able to get a list of Reaction Wheels or Processors."**_

When a player brings up the CactEye GUI, CactEye will search for any available gyroscopes and processors on the currently active craft. If something goes wrong while searching for those two types of parts, this exception will be thrown. Possible reasons are because:

1. Incompatible version of KSP, such as a future release. Particularly if Squad has made any changes to the Reaction Wheel code.

2. A regression bug; a bug caused by an update to the code and failure to properly test the changes.