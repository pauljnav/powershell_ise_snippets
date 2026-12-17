# PowerShell ISE Code Snippets (`CTRL + J`)

In **Windows PowerShell Integrated Scripting Environment (ISE)**, snippets are reusable code templates designed to ease the burden of remembering complex syntax, automate repetitive boilerplate, and speed up script development.

By pressing **`CTRL + J`** (or selecting **Edit → Start Snippets** from the menu), PowerShell ISE opens a context-sensitive dropdown menu containing built-in, user-defined, and module-installed snippets.

This repo is a simple archive of the snippets except for the deprecated `workflow` features.

---

## What PowerShell ISE Offers (Built-in Snippets)

PowerShell ISE includes a broad range of pre-configured snippet templates covering core language structures and script blocks

All code from the ISE snippets is available at end of this document

### 1. Control Flow & Loops
* **`do-until`**: A post-test loop executing code until a condition becomes true.
* **`do-while`**: A post-test loop executing code while a condition is true.
* **`for`**: A standard counter-based loop (`for ($i=0; $i -lt $max; $i++)`).
* **`foreach`**: Iterates over collections (`foreach ($item in $collection) { ... }`).
* **`while`**: Standard conditional while-loop.

### 2. Conditional Logic
* **`if`**: Basic conditional branch (`if ($condition) { ... }`).
* **`if-else`**: Conditional branch with an alternative path (`if ($condition) { ... } else { ... }`).
* **`switch`**: Multi-way branching based on match patterns or values.

### 3. Error Handling
* **`try-finally`**: Runs cleanup code no matter what (`try { ... } finally { ... }`).
* **`try-catch-finally`**: Catches errors and still runs cleanup code (`try { ... } catch [Exception] { ... } finally { ... }`).

### 4. Code Packaging, Modularity & Help
* **`function`**: Basic reusable PowerShell function.
* **`Cmdlet (advanced function)`**: Advanced function with `[CmdletBinding()]`, `param()`, `begin`, `process`, and `end` blocks.
* **`Cmdlet (advanced function) - complete`**: Comprehensive cmdlet template with comment-based help, pipeline support, and full attributes.
* **`Comment block`**: Comment-based help block (`<# ... #>`).

### 5. Classes & DSC (Desired State Configuration)
* **`class (simple)`**: PowerShell OOP class definition (PowerShell 5.0+).
* **`DSC Configuration (simple)`**: Basic Desired State Configuration block.
* **`DSC Configuration (using ConfigurationData)`**: DSC configuration wired to use a `$ConfigurationData` hashtable.
* **`DSC ConfigurationData`**: Template for defining environment/node data used by DSC configurations.
* **`DSC Resource Provider (simple)`**: Scaffold for a basic DSC resource provider.
* **`DSC Resource with Class (simple)`**: Class-based DSC resource template.

---

## Creating Your Own Snippets

The ISE has a feature that allows you to easily extend the snippet library with your own frequently used code patterns.

### Use `New-IseSnippet`

PowerShell ISE provides a native cmdlet to create snippets.

Note that as the ISE is deprecated and no longer in active development,  we wont go into the feature as you can use the Get-Help system and online docs to teach yourself more...

## Archive of Snippets


### class (simple)
```ps1
# Define a class
class TypeName
{
   # Property with validate set
   [ValidateSet("val1", "Val2")]
   [string] $P1

   # Static property
   static [hashtable] $P2

   # Hidden property does not show as result of Get-Member
   hidden [int] $P3

   # Constructor
   TypeName ([string] $s)
   {
       $this.P1 = $s       
   }

   # Static method
   static [void] MemberMethod1([hashtable] $h)
   {
       [TypeName]::P2 = $h
   }

   # Instance method
   [int] MemberMethod2([int] $i)
   {
       $this.P3 = $i
       return $this.P3
   }
}
```

### Cmdlet (advanced functions)

```ps1
<#
.Synopsis
   Short description
.DESCRIPTION
   Long description
.EXAMPLE
   Example of how to use this cmdlet
.EXAMPLE
   Another example of how to use this cmdlet
#>
function Verb-Noun
{
    [CmdletBinding()]
    [Alias()]
    [OutputType([int])]
    Param
    (
        # Param1 help description
        [Parameter(Mandatory=$true,
                   ValueFromPipelineByPropertyName=$true,
                   Position=0)]
        $Param1,

        # Param2 help description
        [int]
        $Param2
    )

    Begin
    {
    }
    Process
    {
    }
    End
    {
    }
}
```

### Cmdlet (advanced functions) - complete

```ps1
<#
.Synopsis
   Short description
.DESCRIPTION
   Long description
.EXAMPLE
   Example of how to use this cmdlet
.EXAMPLE
   Another example of how to use this cmdlet
.INPUTS
   Inputs to this cmdlet (if any)
.OUTPUTS
   Output from this cmdlet (if any)
.NOTES
   General notes
.COMPONENT
   The component this cmdlet belongs to
.ROLE
   The role this cmdlet belongs to
.FUNCTIONALITY
   The functionality that best describes this cmdlet
#>
function Verb-Noun
{
    [CmdletBinding(DefaultParameterSetName='Parameter Set 1', 
                  SupportsShouldProcess=$true, 
                  PositionalBinding=$false,
                  HelpUri = 'http://www.microsoft.com/',
                  ConfirmImpact='Medium')]
    [Alias()]
    [OutputType([String])]
    Param
    (
        # Param1 help description
        [Parameter(Mandatory=$true, 
                   ValueFromPipeline=$true,
                   ValueFromPipelineByPropertyName=$true, 
                   ValueFromRemainingArguments=$false, 
                   Position=0,
                   ParameterSetName='Parameter Set 1')]
        [ValidateNotNull()]
        [ValidateNotNullOrEmpty()]
        [ValidateCount(0,5)]
        [ValidateSet("sun", "moon", "earth")]
        [Alias("p1")] 
        $Param1,

        # Param2 help description
        [Parameter(ParameterSetName='Parameter Set 1')]
        [AllowNull()]
        [AllowEmptyCollection()]
        [AllowEmptyString()]
        [ValidateScript({$true})]
        [ValidateRange(0,5)]
        [int]
        $Param2,

        # Param3 help description
        [Parameter(ParameterSetName='Another Parameter Set')]
        [ValidatePattern("[a-z]*")]
        [ValidateLength(0,15)]
        [String]
        $Param3
    )

    Begin
    {
    }
    Process
    {
        if ($pscmdlet.ShouldProcess("Target", "Operation"))
        {
        }
    }
    End
    {
    }
}
```

### Comment block

```ps1
<#
 # 
#>
```

### do-until

```ps1
do
{
    
}
until ($x -gt 0)
```

### do-while

```ps1
do
{
    
}
while ($x -gt 0)
```

### DSC Configuration (simple)

```ps1
configuration Name
{
    # One can evaluate expressions to get the node list
    # E.g: $AllNodes.Where("Role -eq Web").NodeName
    node ("Node1","Node2","Node3")
    {
        # Call Resource Provider
        # E.g: WindowsFeature, File
        WindowsFeature FriendlyName
        {
           Ensure = "Present"
           Name   = "Feature Name"
        }

        File FriendlyName
        {
            Ensure          = "Present"
            SourcePath      = $SourcePath
            DestinationPath = $DestinationPath
            Type            = "Directory"
            DependsOn       = "[WindowsFeature]FriendlyName"
        }       
    }
}
```

### DSC Configuration (using ConfigurationData)

```ps1
configuration ConfigurationName
{
    # One can evaluate expressions to get the node list
    # E.g: $AllNodes.Where("Role -eq Web").NodeName
    node $AllNodes.Where{$_.Role -eq "WebServer"}.NodeName
    {
        # Call Resource Provider
        # E.g: WindowsFeature, File
        WindowsFeature FriendlyName
        {
           Ensure = "Present"
           Name   = "Feature Name"
        }

        File FriendlyName
        {
            Ensure          = "Present"
            SourcePath      = $SourcePath
            DestinationPath = $DestinationPath
            Type            = "Directory"
            DependsOn       = "[WindowsFeature]FriendlyName"
        }       
    }
}

# ConfigurationName -configurationData <path to ConfigurationData (.psd1) file>
```

### DSC ConfigurationData

```ps1
@{
    AllNodes = @(
        @{
            NodeName = "Node1"
            Role = "WebServer"
            },
        @{
            NodeName = "Node2"
            Role = "SQLServer"
            },
        @{
            NodeName = "Node3"
            Role = "WebServer"
            }
    )
}
# Save ConfigurationData in a file with .psd1 file extension
```

### DSC Resource Provider (simple)

```ps1
Function Get-TargetResource
{
    # TODO: Add parameters here
    # Make sure to use the same parameters for
    # Get-TargetResource, Set-TargetResource, and Test-TargetResource
    param(
    )
}

Function Set-TargetResource
{
    # TODO: Add parameters here
    # Make sure to use the same parameters for
    # Get-TargetResource, Set-TargetResource, and Test-TargetResource
    param(
    )
}

Function Test-TargetResource
{
    # TODO: Add parameters here
    # Make sure to use the same parameters for
    # Get-TargetResource, Set-TargetResource, and Test-TargetResource
    param(
    )
}
```

### DSC Resource with Class (simple)

```ps1
# Defines the values for the resource's Ensure property.
enum Ensure
{
    # The resource must be absent.    
    Absent
    # The resource must be present.    
    Present
}

# [DscResource()] indicates the class is a DSC resource.
[DscResource()]
class NameOfResource
{

    # A DSC resource must define at least one key property.
    [DscProperty(Key)]
    [string]$P1

    # Mandatory indicates the property is required and DSC will guarantee it is set.
    [DscProperty(Mandatory)]
    [Ensure] $P2

    # NotConfigurable properties return additional information about the state of the resource.
    # For example, a Get() method might return the date a resource was last modified.
    # NOTE: These properties are only used by the Get() method and cannot be set in configuration.        
    [DscProperty(NotConfigurable)]
    [Nullable[datetime]] $P3

    [DscProperty()]
    [ValidateSet("val1", "val2")]
    [string] $P4
    
    # Sets the desired state of the resource.
    [void] Set()
    {        
    }        
    
    # Tests if the resource is in the desired state.
    [bool] Test()
    {        
        return $true
    }    
    # Gets the resource's current state.
    [NameOfResource] Get()
    {        
        # NotConfigurable properties are set in the Get method.
        $this.P3 = something
        # Return this instance or construct a new instance.
        return $this 
    }    
}
```

### for

```ps1
for ($i = 1; $i -lt 99; $i++)
{ 
    
}
```

### foreach

```ps1
foreach ($item in $collection)
{
    
}
```

### function

```ps1
function MyFunction ($param1, $param2)
{
    
}
```

### if

```ps1
if ($x -gt $y)
{
    
}
```

### if-else

```ps1
if ($x -lt $y)
{
    
}
else
{
    
}
```

### switch

```ps1
switch ($x)
{
    'value1' {}
    {$_ -in 'A','B','C'} {}
    'value3' {}
    Default {}
}
```

### try-catch-finally

```ps1
try
{
    1/0
}
catch [DivideByZeroException]
{
    Write-Host "Divide by zero exception"
}
catch [System.Net.WebException],[System.Exception]
{
    Write-Host "Other exception"
}
finally
{
    Write-Host "cleaning up ..."
}
```

### try-finally

```ps1
try
{
    
}
finally
{
    
}
```

### while

```ps1
while ($x -gt 0)
{
    
}
```
