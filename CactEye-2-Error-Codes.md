# Introduction

The CactEye 2 mod's code base was redesigned in such a way to make it easier for any plugin developer to troubleshoot problems, should CactEye ever experience a problem or become incompatible with future versions of KSP. It does this by being rather verbose in the log files, and this document details the CactEye error codes and what they mean.

There are two basic types of errors that CactEye will throw: Exceptions and Errors.

Exceptions, such as a NullReferenceExceptions, happens when KSP/CactEye have nothing tangible to do with an error situation, and the system call stack begins to "unwind." These are common when CactEye runs on an incompatible version of KSP, in which Squad has made changes to the KSP API.

Errors are conditions which CactEye is design to specifically look for and attempt to correct. 

