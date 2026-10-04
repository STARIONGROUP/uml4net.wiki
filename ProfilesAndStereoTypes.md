# Profiles and Stereotypes

## What is a Profile?

A `Profile` is a way to **extend UML** for a specific domain without changing UML itself. Think of UML as a general-purpose language. A profile lets you say:

“In my domain, I need extra concepts and properties.”

Examples:

  - A **SysML profile** adds engineering concepts like Block and Requirement
  - A **tool profile** adds tool-specific metadata
  - A **project profile** adds governance or ownership information

A `Profile` defines `Stereotypes`.

## What is a Stereotype?

A `Stereotype` is a label with extra properties that you can apply to a UML element.

Examples:

  - A `<<Block>>` stereotype applied to a Class
  - A `<<Requirement>>` stereotype applied to a Class
  - A `<<auxiliaryResource>>` stereotype applied to a Package

A stereotype:

  - is always defined inside a profile
  - is always applied to an existing UML element
  - can add properties, whose values are traditionally called tagged values

## How stereotypes appear in UML XMI

In UML XMI files:

  - The UML model itself is stored under `uml:Model`
  - Stereotype applications are stored separately, as XML elements of the `xmi:XMI` element, typically after the model
  - Each stereotype application references the UML element it extends via a `base_*` property
  - The namespace of the application identifies the profile (UML 2.5.1 clause 12.3.3)

Example (simplified):

```xml
<MyProfile:Requirement xmi:id="REQ-001" base_Class="Class_123" priority="High"/>
```

In this example the stereotype `Requirement` is applied to the `Class` with the identifier `Class_123`. Its property `priority` has the value `High`.

## Reading stereotype applications

Stereotype applications are not UML elements and are not nested inside the element they extend. uml4net reads each one into a `StereoTypeApplication` and **resolves** it once the model is read:

| Property | Content |
|---|---|
| `XmiId`, `XmiUuid` | the identity of the application |
| `StereoTypeName`, `ProfileName`, `NamespaceUri` | the applied stereotype and its profile, as read |
| `MetaClass`, `ElementIdentifier` | the `base_*` property and the identifier of the extended element, as read |
| `Stereotype` | the applied `IStereotype`; null when the profile is not available |
| `ExtendedElement` | the element the stereotype is applied to; null when it could not be resolved |
| `TaggedValues` | the values of the stereotype's properties, in the order in which they were read |
| `Attributes` | the values that were serialized as XML attributes, as raw strings |

The profile is found by its URI, its `org.omg.xmi.nsURI` tag, the location of the profile document, or its prefix. The profile document must be available to the reader, like any other external document (see [[uml4net.xmi project|uml4net.xmi.project]]).

Each `TaggedValue` holds the `Property` of the stereotype it is a value of, the `RawValues` as read, and the typed `Values`, according to the type of the property:

| Property type | Value |
|---|---|
| Boolean, Integer, Real, String | `bool`, `int`, `double`, `string` |
| UnlimitedNatural | `int`, with `int.MaxValue` for `*` |
| Enumeration | the `IEnumerationLiteral` |
| Class (a reference) | the referenced `IXmiElement` |

The applications of a document are also registered with the element they extend, so they can be queried from the element:

```csharp
var reader = XmiReaderBuilder.Create()
    .UsingSettings(x => x.LocalReferenceBasePath = <...folder that contains the profile...>)
    .WithLogger(loggerFactory)
    .Build();

var xmiReaderResult = reader.Read(<path-to-the-XMI-file>);

// all the stereotype applications of the document
foreach (var application in xmiReaderResult.XmiRoot.StereoTypeApplications)
{
    Console.WriteLine($"{application.ProfileName}:{application.StereoTypeName} applied to {application.ElementIdentifier}");
}

// the applications of one element
var @class = <...an element of the model...>;

var block = @class.QueryStereoTypeApplication("Block");
var isEncapsulated = block?.QueryTaggedValue("isEncapsulated")?.Values.SingleOrDefault();

foreach (var application in @class.QueryStereoTypeApplications())
{
    Console.WriteLine(application.Stereotype?.Name);
}
```

## Writing stereotype applications

Stereotype applications are written by the `IXmiWriter` overload that takes the `XmiRoot` (see [[uml4net.xmi project|uml4net.xmi.project]]). They are written from their resolved state, so an application that is created or changed in code is written: the typed `Values` of a tagged value are written when there are any, and a tagged value that could not be typed is written back as it was read.
