<img src="https://raw.githubusercontent.com/STARIONGROUP/uml4net/master/uml4net-logo.png" width="350">

**uml4net** is a .NET implementation of the [OMG UML specification](https://www.omg.org/spec/UML/). It is typically used to read a UML model from an XMI file, [[generate code|Code-Generation-Tutorial]] on the basis of its content, and write the model back to XMI. A large part of the classes contained in the various projects are [[code generated|uml4net.CodeGenerator.project]] using uml4net itself by parsing the **Normative Machine Readable Documents** provided with the spec:

| Description | URL |
| ----------- | --- |
| UML 2.5.1 Abstract Syntax Metamodel | [UML/20161101/UML.xmi](https://www.omg.org/spec/UML/20161101/UML.xmi) |
| UML 2.5.1 Primitive Types | [UML/20161101/PrimitiveTypes.xmi](https://www.omg.org/spec/UML/20161101/PrimitiveTypes.xmi) |
| UML 2.5.1 Standard Profile | [ 	UML/20161101/StandardProfile.xmi](https://www.omg.org/spec/UML/20161101/StandardProfile.xmi) |
| UML 2.5.1 Diagram Interchange Metamodel | [UML/20161101/UMLDI.xmi](https://www.omg.org/spec/UML/20161101/UMLDI.xmi) |

The **uml4net** solution contains the following libraries/packages:

  - `uml4net`: The core [[library/project|uml4net.project]] that contains all the class definitions as they appear in the UML 2.5.1 specification.
  - `uml4net.Extensions`: A [[library/project|uml4net.Extensions.project]] that provides extension methods for the uml4net library/project. 
  - `uml4net.xmi`: A [[library/project|uml4net.xmi.project]] with a typed XMI reader and writer, to read a UML model from an XMI 2.5.1 document and write it back, also as Canonical XMI.
  - `uml4net.xmi.Extensions.EnterpriseArchitect`: An XMI reader extension to read Enterprise Architect XMI exports.
  - `uml4net.HandleBars`: A [[library/project|uml4net.HandleBars.project]] that provides [HandleBars](https://github.com/Handlebars-Net/Handlebars.Net) helpers to support code generation.
  - `uml4net.Reporting`: A [[library/project|uml4net.Reporting.project]] that provides a number of report generators (html, xlsx, text) that generate documentation on the basis of the loaded UML model.
  - `uml4net.Tools`: A [[commandline application|uml4net.Tools.project]] that is used to generate reports on the contents of a UML model. Find the documentation [here](https://github.com/STARIONGROUP/uml4net/wiki/uml4net.Tools).

## Reading a UML model

Reading a UML model is straightforward and is done using the an `IXmiReader`. An instance of `IXmiReader` is created using the `XmiReaderBuilder`. Once the reader is available, point it to a UML model you want to read and you're of to the races:

```
var reader = XmiReaderBuilder.Create()
    .Build();

var xmiReaderResult = reader.Read("path-to-your-model");

var rootPackage = xmiReaderResult.QueryRoot("<xmi:id-of-the-root-package-you-are-interested-in>");
```

The `IXmiReader` can be configured with the `IXmiReaderSettings` interface, read more about reading an XMI document [here](uml4net.xmi.project)

With Uml4Net it is also possible to process **StereoTypes** that have been applied to UML elements: their applications are resolved against their profile, their tagged values are typed, and they are written back. Read more about that [here](ProfilesAndStereoTypes).

## Writing a UML model

A model is written with an `IXmiWriter`, created with the `XmiWriterBuilder`. Writing the top-level elements of a document together with its `XmiRoot` writes the whole document back, including its documentation, MOF tags, stereotype applications and the content uml4net does not model:

```
var writer = XmiWriterBuilder.Create()
    .Build();

writer.Write(xmiReaderResult.DocumentRootElements, "path-to-the-written-model", xmiReaderResult.XmiRoot);
```

The `IXmiWriter` is configured with the `IXmiWriterSettings` interface, for example to include the packages that referenced elements belong to instead of writing `href` references, or to write Canonical XMI (XMI 2.5.1 Annex B). Read more about writing an XMI document [here](uml4net.xmi.project).

The deliberate design choices of uml4net, in the object model and in the XMI it writes, are recorded in [design-decisions.md](https://github.com/STARIONGROUP/uml4net/blob/development/design-decisions.md).

## Code Quality

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=coverage)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_uml4net&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_uml4net)

## Installation

The package are available on Nuget at:

  - [uml4net](https://www.nuget.org/packages/uml4net): ![NuGet Version](https://img.shields.io/nuget/v/uml4net)
  - [uml4net.Extensions](https://www.nuget.org/packages/uml4net.Extensions): ![NuGet Version](https://img.shields.io/nuget/v/uml4net.Extensions)
  - [uml4net.xmi](https://www.nuget.org/packages/uml4net.xmi): ![NuGet Version](https://img.shields.io/nuget/v/uml4net.xmi)
  - [uml4net.HandleBars](https://www.nuget.org/packages/uml4net.HandleBars): ![NuGet Version](https://img.shields.io/nuget/v/uml4net.HandleBars)
  - [uml4net.Reporting](https://www.nuget.org/packages/uml4net.Reporting): ![NuGet Version](https://img.shields.io/nuget/v/uml4net.Reporting)
  - [uml4net.Tools](https://www.nuget.org/packages/uml4net.Tools): ![NuGet Version](https://img.shields.io/nuget/v/uml4net.Tools)
  - [uml4net.xmi.Extensions.EnterpriseArchitect](https://www.nuget.org/packages/uml4net.xmi.Extensions.EnterpriseArchitect): ![NuGet Version](https://img.shields.io/nuget/v/uml4net.xmi.Extensions.EnterpriseArchitect)

## Build Status

GitHub actions are used to build and test the uml4net libraries

Branch | Build Status
------- | :------------
Master | ![Build Status](https://github.com/STARIONGROUP/uml4net/actions/workflows/CodeQuality.yml/badge.svg?branch=master)
Development | ![Build Status](https://github.com/STARIONGROUP/uml4net/actions/workflows/CodeQuality.yml/badge.svg?branch=development)

## UML Documentation

The Object Management Group (OMG) is an international technology standards consortium. It was founded in 1989 with the goal of creating and maintaining vendor-neutral, interoperable, and portable standards for distributed computing. UML is one of the standards provided by OMG at http://www.omg.org/spec/UML/

# License

The uml4net libraries are provided to the community under the Apache License 2.0.

# Contributions

Contributions to the code-base are welcome. However, before we can accept your contributions we ask any contributor to sign the Contributor License Agreement (CLA) and send this digitaly signed to s.gerene@stariongroup.eu. You can find the CLA's in the CLA folder.

[Contribution guidelines for this project](.github/CONTRIBUTING.md)