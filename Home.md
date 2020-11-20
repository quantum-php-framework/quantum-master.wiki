Quantum Framework Docs
Introduction
Introduction
Requirements
Basic Structure
Coding conventions
Getting Started
Setup
The Quantum Api Classes
The Quantum Api Classes
The QString class
The File class
The ValueTree class
The Request class
The QM class helper
Quantum\Math
The Kernel
The Kernel
Dependencies
Kernel Middlewares
The Application Level
Quantum Hosted Apps
Structure
Hosted App Architecture
Hosted App Configuration
Routes
Middlewares
Controllers
Request API Cascade
Models
CRUD Interfaces
Templates
Views
The Templating Engine
Helpers
Events
Observers
Database Access
Cron Jobs
The Shared Application Layer
Webroot
Logging
External Logging Services
App Error Messages
Api Error Messages
Profiler
Helper Functions
HMVC Architecture
Migrations
Single or Multi App Setup
Cache
Cross-Origin Resource Sharing (CORS)
Responses (PSR7 Implementation)
ServerRequestMessage (PSR7 Implementation)
Full Page Cache
Authorization
Login, Logout, Authentication
Route Access
The Teleport CLI
The Teleport Command Line Interface
Tests
Creating tests
Shared Services
Introduction
Introduction
Introduction
Quantum Framework (QM) is a MVC framework designed for rapid development by providing a strict set of tools.

It is built on top the Quantum\Api.

The Quantum Framework is composed primarily of the kernel, middlewares and application level.

It is designed to host a single or multiple applications each one residing in it its domain or subdomain.

The Kernel handles all requests and creates an environment to boot an application.

An application is composed of Controllers, Models, Views, Middlewares, Observers, Helpers, Templates and Filters.

Each application can be completely isolated or use a pool of "shared" components like the previously described.

Every page is defined through the use of  a route, all routes are defined on a per application basis and exist in the app configuration folder in a file called routes.php.

 

 

 

Introduction
Requirements
Minimum System Requirements:

Php 5.6
Mysql, MariaDB
Apache Mod Rewrite
Introduction
Basic Structure
The root quantum Framework folder structure contains the following folders:

fd.png

Composer: All composer components and composer.json
Quantum: The main Quantum Folder
Tests: Contains a test Suite
Webroot: This is the folder that your domain should point to
Inside The quantum framework we will find the following structure:

2.png

Apps:Contains the hosted and shared apps
Extras: Contains docs
Kernel: Contains all the kernel modules and classes
Local: Configuration, Logging, Etc, Lib, Var
Script: Contains teleport and cron.php
 

 

Introduction
Coding conventions
This guide extends and expands on PSR-1, the basic coding standard.

The intent of this guide is to reduce cognitive friction when scanning code from different authors. It does so by enumerating a shared set of rules and expectations about how to format PHP code.

The style rules herein are derived from commonalities among the various member projects. When various authors collaborate across multiple projects, it helps to have one set of guidelines to be used among all those projects. Thus, the benefit of this guide is not in the rules themselves, but in the sharing of those rules.

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in RFC 2119.

1. Overview
Code MUST follow a “coding style guide” PSR [PSR-1].

Code MUST use 4 spaces for indenting, not tabs.

There MUST NOT be a hard limit on line length; the soft limit MUST be 120 characters; lines SHOULD be 80 characters or less.

There MUST be one blank line after the namespace declaration, and there MUST be one blank line after the block of use declarations.

Opening braces for classes MUST go on the next line, and closing braces MUST go on the next line after the body.

Opening braces for methods MUST go on the next line, and closing braces MUST go on the next line after the body.

Visibility MUST be declared on all properties and methods; abstract and finalMUST be declared before the visibility; static MUST be declared after the visibility.

Control structure keywords MUST have one space after them; method and function calls MUST NOT.

Opening braces for control structures MUST go on the same line, and closing braces MUST go on the next line after the body.

Opening parentheses for control structures MUST NOT have a space after them, and closing parentheses for control structures MUST NOT have a space before.

1.1. Example
This example encompasses some of the rules below as a quick overview:

<?php
namespace Vendor\Package;

use FooInterface;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class Foo extends Bar implements FooInterface
{
    public function sampleMethod($a, $b = null)
    {
        if ($a === $b) {
            bar();
        } elseif ($a > $b) {
            $foo->bar($arg1);
        } else {
            BazClass::bar($arg2, $arg3);
        }
    }

    final public static function bar()
    {
        // method body
    }
}
2. General
2.1. Basic Coding Standard
Code MUST follow all rules outlined in PSR-1.

2.2. Files
All PHP files MUST use the Unix LF (linefeed) line ending.

All PHP files MUST end with a single blank line.

The closing ?> tag MUST be omitted from files containing only PHP.

2.3. Lines
There MUST NOT be a hard limit on line length.

The soft limit on line length MUST be 120 characters; automated style checkers MUST warn but MUST NOT error at the soft limit.

Lines SHOULD NOT be longer than 80 characters; lines longer than that SHOULD be split into multiple subsequent lines of no more than 80 characters each.

There MUST NOT be trailing whitespace at the end of non-blank lines.

Blank lines MAY be added to improve readability and to indicate related blocks of code.

There MUST NOT be more than one statement per line.

2.4. Indenting
Code MUST use an indent of 4 spaces, and MUST NOT use tabs for indenting.

N.b.: Using only spaces, and not mixing spaces with tabs, helps to avoid problems with diffs, patches, history, and annotations. The use of spaces also makes it easy to insert fine-grained sub-indentation for inter-line alignment.

2.5. Keywords and True/False/Null
PHP keywords MUST be in lower case.

The PHP constants true, false, and null MUST be in lower case.

3. Namespace and Use Declarations
When present, there MUST be one blank line after the namespace declaration.

When present, all use declarations MUST go after the namespace declaration.

There MUST be one use keyword per declaration.

There MUST be one blank line after the use block.

For example:

<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

// ... additional PHP code ...

4. Classes, Properties, and Methods
The term “class” refers to all classes, interfaces, and traits.

4.1. Extends and Implements
The extends and implements keywords MUST be declared on the same line as the class name.

The opening brace for the class MUST go on its own line; the closing brace for the class MUST go on the next line after the body.

<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class ClassName extends ParentClass implements \ArrayAccess, \Countable
{
    // constants, properties, methods
}
Lists of implements MAY be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list MUST be on the next line, and there MUST be only one interface per line.

<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class ClassName extends ParentClass implements
    \ArrayAccess,
    \Countable,
    \Serializable
{
    // constants, properties, methods
}
4.2. Properties
Visibility MUST be declared on all properties.

The var keyword MUST NOT be used to declare a property.

There MUST NOT be more than one property declared per statement.

Property names SHOULD NOT be prefixed with a single underscore to indicate protected or private visibility.

A property declaration looks like the following.

<?php
namespace Vendor\Package;

class ClassName
{
    public $foo = null;
}
4.3. Methods
Visibility MUST be declared on all methods.

Method names SHOULD NOT be prefixed with a single underscore to indicate protected or private visibility.

Method names MUST NOT be declared with a space after the method name. The opening brace MUST go on its own line, and the closing brace MUST go on the next line following the body. There MUST NOT be a space after the opening parenthesis, and there MUST NOT be a space before the closing parenthesis.

A method declaration looks like the following. Note the placement of parentheses, commas, spaces, and braces:

<?php
namespace Vendor\Package;

class ClassName
{
    public function fooBarBaz($arg1, &$arg2, $arg3 = [])
    {
        // method body
    }
}
4.4. Method Arguments
In the argument list, there MUST NOT be a space before each comma, and there MUST be one space after each comma.

Method arguments with default values MUST go at the end of the argument list.

<?php
namespace Vendor\Package;

class ClassName
{
    public function foo($arg1, &$arg2, $arg3 = [])
    {
        // method body
    }
}
Argument lists MAY be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list MUST be on the next line, and there MUST be only one argument per line.

When the argument list is split across multiple lines, the closing parenthesis and opening brace MUST be placed together on their own line with one space between them.

<?php
namespace Vendor\Package;

class ClassName
{
    public function aVeryLongMethodName(
        ClassTypeHint $arg1,
        &$arg2,
        array $arg3 = []
    ) {
        // method body
    }
}
4.5. abstract, final, and static
When present, the abstract and final declarations MUST precede the visibility declaration.

When present, the static declaration MUST come after the visibility declaration.

<?php
namespace Vendor\Package;

abstract class ClassName
{
    protected static $foo;

    abstract protected function zim();

    final public static function bar()
    {
        // method body
    }
}
4.6. Method and Function Calls
When making a method or function call, there MUST NOT be a space between the method or function name and the opening parenthesis, there MUST NOT be a space after the opening parenthesis, and there MUST NOT be a space before the closing parenthesis. In the argument list, there MUST NOT be a space before each comma, and there MUST be one space after each comma.

<?php
bar();
$foo->bar($arg1);
Foo::bar($arg2, $arg3);
Argument lists MAY be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list MUST be on the next line, and there MUST be only one argument per line.

<?php
$foo->bar(
    $longArgument,
    $longerArgument,
    $muchLongerArgument
);
5. Control Structures
The general style rules for control structures are as follows:

There MUST be one space after the control structure keyword
There MUST NOT be a space after the opening parenthesis
There MUST NOT be a space before the closing parenthesis
There MUST be one space between the closing parenthesis and the opening brace
The structure body MUST be indented once
The closing brace MUST be on the next line after the body
The body of each structure MUST be enclosed by braces. This standardizes how the structures look, and reduces the likelihood of introducing errors as new lines get added to the body.

5.1. if, elseif, else
An if structure looks like the following. Note the placement of parentheses, spaces, and braces; and that else and elseif are on the same line as the closing brace from the earlier body.

<?php
if ($expr1) {
    // if body
} elseif ($expr2) {
    // elseif body
} else {
    // else body;
}
The keyword elseif SHOULD be used instead of else if so that all control keywords look like single words.

5.2. switch, case
A switch structure looks like the following. Note the placement of parentheses, spaces, and braces. The case statement MUST be indented once from switch, and the breakkeyword (or other terminating keyword) MUST be indented at the same level as the casebody. There MUST be a comment such as // no break when fall-through is intentional in a non-empty case body.

<?php
switch ($expr) {
    case 0:
        echo 'First case, with a break';
        break;
    case 1:
        echo 'Second case, which falls through';
        // no break
    case 2:
    case 3:
    case 4:
        echo 'Third case, return instead of break';
        return;
    default:
        echo 'Default case';
        break;
}
5.3. while, do while
A while statement looks like the following. Note the placement of parentheses, spaces, and braces.

<?php
while ($expr) {
    // structure body
}
Similarly, a do while statement looks like the following. Note the placement of parentheses, spaces, and braces.

<?php
do {
    // structure body;
} while ($expr);
5.4. for
A for statement looks like the following. Note the placement of parentheses, spaces, and braces.

<?php
for ($i = 0; $i < 10; $i++) {
    // for body
}
5.5. foreach
A foreach statement looks like the following. Note the placement of parentheses, spaces, and braces.

<?php
foreach ($iterable as $key => $value) {
    // foreach body
}
5.6. try, catch
A try catch block looks like the following. Note the placement of parentheses, spaces, and braces.

<?php
try {
    // try body
} catch (FirstExceptionType $e) {
    // catch body
} catch (OtherExceptionType $e) {
    // catch body
}
6. Closures
Closures MUST be declared with a space after the function keyword, and a space before and after the use keyword.

The opening brace MUST go on the same line, and the closing brace MUST go on the next line following the body.

There MUST NOT be a space after the opening parenthesis of the argument list or variable list, and there MUST NOT be a space before the closing parenthesis of the argument list or variable list.

In the argument list and variable list, there MUST NOT be a space before each comma, and there MUST be one space after each comma.

Closure arguments with default values MUST go at the end of the argument list.

A closure declaration looks like the following. Note the placement of parentheses, commas, spaces, and braces:

<?php
$closureWithArgs = function ($arg1, $arg2) {
    // body
};

$closureWithArgsAndVars = function ($arg1, $arg2) use ($var1, $var2) {
    // body
};
Argument lists and variable lists MAY be split across multiple lines, where each subsequent line is indented once. When doing so, the first item in the list MUST be on the next line, and there MUST be only one argument or variable per line.

When the ending list (whether of arguments or variables) is split across multiple lines, the closing parenthesis and opening brace MUST be placed together on their own line with one space between them.

The following are examples of closures with and without argument lists and variable lists split across multiple lines.

<?php
$longArgs_noVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) {
    // body
};

$noArgs_longVars = function () use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
    // body
};

$longArgs_longVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
    // body
};

$longArgs_shortVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) use ($var1) {
    // body
};

$shortArgs_longVars = function ($arg) use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
    // body
};
Note that the formatting rules also apply when the closure is used directly in a function or method call as an argument.

<?php
$foo->bar(
    $arg1,
    function ($arg2) use ($var1) {
        // body
    },
    $arg3
);
7. Conclusion
There are many elements of style and practice intentionally omitted by this guide. These include but are not limited to:

Declaration of global variables and global constants

Declaration of functions

Operators and assignment

Inter-line alignment

Comments and documentation blocks

Class name prefixes and suffixes

Best practices

Future recommendations MAY revise and extend this guide to address those or other elements of style and practice.

Getting Started
Getting Started
Setup
This should be a starting point to getting started with the Quantum Framework.

Grab the repository from:

Modify environment.php
The Quantum Api Classes
The Quantum Api Classes
The Quantum Api Classes
The Quantum Api is a comprehensive set of classes that provide foundation for both the Quantum Kernel and the Hosted Apps.

It contains methods that expand on the Native PHP API and encapsulate functionality that simplifies complex operations to primitives like strings arrays and files, classes like QString, Valuetree and QFile.

The complete Api Auto Generated Documentation can be autogenerated with both Doxygen and PhpDocumentor from Teleport.

Generating Docs
cd quantum/script

Teleport Quantum Api Docs
./teleport doxygen-api-docs
./teleport phpdoc-api-docs

Teleport Quantum App Docs
./teleport doxygen-apps-docs
./teleport phpdoc-apps-docs

Teleport Quantum Global Docs
./teleport doxygen-global-docs
./teleport phpdoc-global-docs
This generates the documentation on the extras/docs/generated folder.

Current Classes
Containers
NanoInjectorContainer
Events
Event
EventDispatchException
EventRegisterException
EventsManager
Observer
Middleware
Foundation
Request
MaintenanceMode
PostTooLargeException
PrettyErrors
ValidateAllowedCountries
ValidateAllowedIps
ValidateAppRateLimit
ValidateAppStatus
ValidateCSRF
ValidateCSRFException
ValidateKernelRateLimit
ValidatePostSize
Serialize
SerializedHash
Serializer
Streams
CSVOutputStream
ActiverecordModel
ApiException
ApiOutput
ArrayToXml
AutoGetterSetter
AutoGetterSetterTestChild
Autoloader
BrowserDetector
CannotPerformOperationException
Client
CompressedStorage
Config
Controller
ControllerFactory
ControllerHook
ControllerHooksManager
ControllerRoute
Cookies
Crypto
CSRF
CurlRequest
Database
Date
Enum
Exception
Exec
File
Filters
Form
FormElementsFactory
FormParam
GeoIp
HashId
HelperLoader
HostedApp
HostedAppFactory
HttpException
Import
InternalPathResolver
InvalidHashException
Kernel
KeyGenerator
Logger
Mailer
MaxmindGeoIp
Multiton
NanoId
Output
Paginator
PasswordPolicy
PasswordStorage
Profiler
QString
RateLimiterFactory
Request
RequestParamValidator
Router
RoutesRegistry
RSACrypto
RuntimeRegistry
Security
Session
Singleton
SlowHash
StringValidator
SystemEncryptor
Table
TableElementsFactory
Utilities
Uuid
Validation
ValueTree
ZipFile
 

 

The Quantum Api Classes
The QString class
The  QString class is a powerful String manipulation tool.

You can create a new QString through the following methods:

$string = new Quantum\String('some text');
$string = qs('some text');
$string = $string->toUppercase();
it can be casted natively by PHP because of the __toString() class implementation.

Some of the available methods.

Always use the latest auto generated api docs generated by Teleport.

__construct ($text='', $encoding=null)
 
 __toString ()

getEncoding ()

getText ()

isAlpha ()

isNumber ()

isInteger ()

isDecimal ()

isFloat ()

isDouble ()

isNumeric ()

isAlphanumeric ()

isAlphaNumericWithSpaces ()

isAlphaNumericWithSpaceAndDash ()

isHexadecimal ()

isJson ()

isMultiByte ()

isLowerCase ()

isBase64 ()

isSerialized ()

isUpperCase ()

isDate ()

isEmail ()

isUrl ()

isIp ()

isMacAddress ()

isRegex ()

isDomain ()

isIpV6 ()

isUuid ()

isRgbColor ()

hasLowerCase ()

hasUpperCase ()

lines ()

ensureRight ($substring)

ensureLeft ($substring)

countSubstr ($substring, $caseSensitive=true)

dasherize ()

split ($pattern, $limit=null)

toArray ()

underscored ()

upperCaseFirst ()

lowerCaseFirst ()

longestCommonSubstring ($otherStr)

longestCommonPrefix ($otherStr)

titleize ($ignore=null)

humanize ()

tidy ()

insert ($substring, $index)

insertBeforeLastOcurrenceOf ($substring, $needle)

insertBeforeFirstOcurrenceOf ($substring, $needle)

insertAfterLastOcurrenceOf ($substring, $needle)

insertAfterFirstOcurrenceOf ($substring, $needle)

surround ($substring)

swapCase ()

toBoolean ()

crc32 ()

crc32b ()

md5 ()

hash ($algo='sha256')

hashCode ()

sha1 ()

crypt ($salt=null)

length ()

width ()

count ()

append ($string)

prepend ($string)

isEmpty ()

isNotEmpty ()

clear ()

equals ($string)

notEquals ($string)

equalsIgnoreCase ($string)

compare ($string)

compareIgnoreCase ($string)

slowCompare ($string)

compareNaturalIgnoreCase ($string)

compareNatural ($string)

startsWith ($needles)

startsWithIgnoreCase ($needles)

endsWith ($needles)

endsWithIgnoreCase ($needles)

collapseWhitespace ()

stripWhitespace ()

safeTruncate ($length, $substring='')

slice ($start, $end=null)

contains ($needles)

containsIgnoreCase ($needles)

containsWholeWord ($word)

containsWholeWordIgnoreCase ($word)

indexOfWholeWord ($word)

indexOfWholeWordIgnoreCase ($word)

containsAnyOf ($needles)

containsOnly ($needles)

containsNonWhitespaceChars ()

containsWhitespaceChars ()

indexOf ($needles)

indexOfIgnoreCase ($needles)

lastIndexOf ($needles)

lastIndexOfIgnoreCase ($needles)

getLastCharacter ()

getFirstCharacter ()

substring ($start, $end)

dropLastCharacters ($numberToDrop)

dropFirstCharacters ($numberToDrop)

getLastCharacters ($numCharacters)

getFirstCharacters ($numCharacters)

fromFirstOccurrenceOf ($string, $includeSubStringInResult=false, $ignoreCase=false)

fromLastOccurrenceOf ($string, $includeSubStringInResult=false, $ignoreCase=false)

upToFirstOccurrenceOf ($string, $includeSubStringInResult=false, $ignoreCase=false)

upToLastOccurrenceOf ($string, $includeSubStringInResult=false, $ignoreCase=false)

trim ()

trimStart ()

trimEnd ()

trimCharactersAtStart ($character_mask)

trimCharactersAtEnd ($character_mask)

toUpperCase ()

toLowerCase ()

replaceSection ($startIndex, $length, $stringToInsert)

replace ($needles, $replacement, $ignoreCase=false)

remove ($needles, $ignoreCase=false)

replaceCharacters ($charactersToReplace, $charactersToInsertInstead)

retainCharacters ($charactersToRetain)

removeCharacters ($charactersToRemove)

replaceFirstOccurrenceOf ($needle, $replacement, $ignoreCase=false)

initialSectionContainingOnly ($permittedCharacters)

initialSectionNotContaining ($charactersToStopAt)

isQuotedString ()

unquoted ()

quoted ($quoteCharacter='"')

paddedLeft ($string, $length)

paddedRight ($string, $length)

paddedBoth ($string, $length)

render ()

stripTags ()

getIntValue ()

getFloatValue ()

tokenize ($token)

getBoolValue ()

getDecimalValue ($decimals=2, $dec_point=".", $thousands_sep=",")

getHexValue ()

toUTF8 ()

toUTF16 ()

toUTF32 ()

convertEncoding ($encoding="UTF-8")

swapWith (QString &$string)

getLevenshteinDistance ($string)

calculateSimilarity ($string)

wordwrap ($string, $width=75, $break="\n", $cut=false)

htmlentities ()

htmlspecialchars ()

at ($index)

quoteMetaTags ()

addCSlashes ()

addSlashes ()

bin2hex ()

ucWords ()

serialize ()

toJson ()

toRot13 ()

slug ($separator='-')

stripPunctuation ()

delimit ($delimiter)

toAscii ()

toSpaces ($tabLength=4)

toTabs ($tabLength=4)

toTitleCase ()

toCamelCase ()

toStudlyCase ()

toSnakeCase ($delimiter='_')

toBase64UrlEncode ()

shuffle ()

reverse ()

repeat ($rounds)

explode ($delimiter)

getNumBytes ()

getWordCount ()

getSentenceCount ()

getNumBytesAsUTF8 ()

getNumBytesAsUTF16 ()

getNumBytesAsUTF32 ()

withHtmlLineBreak ()

truncate ($limit=100, $end='...')

truncateWords ($words=100, $end='...')

offsetExists ($offset)

offsetGet ($offset)

offsetSet ($offset, $value)

offsetUnset ($offset)

getIterator ()

regexReplace ($pattern, $replacement, $options='msr')

hexDump ($newline="<br/>")

validate ($type)

toStdString ()

sanitizeSQL ()

sanitizeParanoid ()

sanitizeSystem ()

sanitizeHtml ()

sanitizeLDAP ()
 

 

The Quantum Api Classes
The File class
The Quantum File provides file creation and manipulation.

You can create a file through the following methods

$file = new Quantum\File($path);
$file = qf($path);
Available Methods:

__construct ($path="")

__toString ()

setPath ($path)

replaceContent ($contents)

setContent ($contents, $save=false)

create ($contents="")

save ()

load ()

hasBeenLoaded ()

getContents ()

delete ()

info ()

getParentDirPath ()

getExtension ()

getFileNameWithoutExtension ()

getFileName ()

getParentDirectory ()

getPath ()

getSize ()

getFormattedSize ()

getMD5 ()

getSHA1 ()

hash ($algo="sha256")

getRealPath ()

getChildFile ($filename)

getSiblingFile ($filename)

isAChildOf ($potentialParentDirectory)

getPathUpToLastSlash ()

hasWriteAccess ()

changeMode ($mode)

setReadOnly ($shouldBeReadOnly)

setForPublicWriteAccess ()

getStat ()

getOwnerId ()

getLastAccessTimeStamp ()

getLastModificationTimeStamp ()

getLastInodeChangeTimeStamp ()

getLastAccessDateTime ()

getLastModificationDateTime ()

getLastInodeChangeDateTime ()

getOwner ()

getOwnerName ()

getFileSystemRoot ()

getFileIdentifier ($algo="sha1")

getUniqueReplacementFileName ()

getContentsHash ($algo="sha256")

copy ($dest)

move ($target)

rename ($target)

touch ()

isExecutable ()

isSymbolicLink ()

isFile ()

isDirectory ()

isUploadedFile ()

exists ()

existsAsFile ()

isHidden ()

reload ()

loadAsArray ()

loadAsString ()

loadAsCsv ()

loadAsJson ()

encryptWithSystemEncryptor ()

decryptWithSystemEncryptor ()

encrypt ($key)

decrypt ($key)

createZip ($target)

getChildFiles ()

getNumChildFiles ()

containsSubDirectories ()

appendText ($textToAppend)

hasIdenticalContentTo ($target)

setLuckySevenPermissions ()

setAsExecutable ()

execute ()

getDirectorySize ()

getFileSize ()

pushToClient ()

hasText ($string)

lock ()

unlock ()

createSymbolicLink ($target)

getLinkedTarget ()

isAbsolutePath ()

getRelativePathFrom ($to)

getFirstSubdirectory ()

getSubDirectories ()

hasChildFile ($fileName)

scandir ()

findFileInChildDirectories ($filename)

isDirectoryEmpty ()

deleteAllChildFilesExcept ($filename)
The Quantum Api Classes
The ValueTree class
The ValueTree class provides functionality for encapsulating php arrays into a container able to transform and modify.

It can be locked and immutable to ensure data integrity.

It encompasses most of PHP array functions into a simple interface.

It contains methods for setting, getting, checking if method exists and export to codebase.

Valuetrees behave exactly like an array because they implement the ArrayAccess, Countable and IteratorAggregate interfaces.

You can create a new ValueTree like:

$v = new Quantum\Valuetree();
$v = new_vt($array);

$v->set($key, $value);

Locked Valuetree:
$v = new_locked_vt();
or 
$v->setLocked(true);
Available methods:

__construct ($properties=array(), $shouldBeLocked=false, $shouldBeUnmutable=false)
 
 	set ($propertyName, $value)
 
 	setUnmutable ($shouldBeUnmutable)
 
 	setLocked ($shouldBeLocked)
 
 	isUnmutable ()
 
 	isLocked ()
 
 	get ($propertyName, $fallbackValue=false)
 
 	getByIndex ($index)
 
 	has ($propertyName)
 
 	remove ($propertyName)
 
 	removeByValue ($value)
 
 	getNumChildren ()
 
 	size ()
 
 	first ()
 
 	last ()
 
 	count ()
 
 	getIterator ()
 
 	current ()
 
 	add ($element)
 
 	next ()
 
 	prev ()
 
 	reset ()
 
 	clear ()
 
 	removeAllProperties ()
 
 	toJson ()
 
 	indexOf ($propertyName)
 
 	getProperties ()
 
 	__call ($method, $args)
 
 	isEmpty ()
 
 	offsetSet ($offset, $value)
 
 	offsetExists ($offset)
 
 	offsetUnset ($offset)
 
 	offsetGet ($offset)
 
 	debug ($data=null, &$objects=array())
 
 	serialize ()
 
 	setProperties ($properties)
 
 	replaceProperties ($properties)
 
 	changeKeysCase ($case=CASE_LOWER)
 
 	all ()
 
 	getArray ()
 
 	getKeyFromValue ($value)
 
 	hasValue ($value)
 
 	isMissingParam ($paramKey)
 
 	mergeArray ($params)
 
 	mergeValueTree (ValueTree $otherTree)
 
 	changeKeysToUpperCase ()
 
 	changeKeysToLowerCase ()
 
 	chunk ($size, $preserve_keys=false)
 
 	getColumnValues ($column_key, $index_key=null)
 
 	toCommaSeparatedString ()
 
 	implode ($glue)
 
 	sortAlphabeticallyByValue ()
 
 	toKeyPair ($key, $valueKey)
 
 	withChildrenKeys ($keys)
 

The Quantum Api Classes
The Request class
The Request class is a PSR Request Handler.

it is intended to be used at both the Kernel and Application layer.

When used through the Application layer it is automatically injected into a Controller.

You can access the request in the controller:

SomeController:

public function index()
{
   $title = this->request->getPostParam('title');
}
If located outside the controller you can access the request through the QM helper class.

$foo = QM:request()->getParam('var');
It contains classes for retrieving parameters, http_methods and namely everything request handled.

It is created by the Kernel during Kernel Construction so its available virtually everywhere.

Available Methods:

getInstance()
isPost()
isGet()
isPut()
isDelete()
getMethod()
getPostParam()
getGetParam()
getRequestParam()
getCookieParam()
getRawPost()
getRawGet()
getRawCookie()
getRawPostParam()
getRawGetParam()
getRawCookieParam()
getRawParam()
getParam()
isMissingParam()
hasParam()
hasNonEmptyParam()
hasEmptyParam()
hasPostParam()
hasGetParam()
hasRequestParam()
hasCookieParam()
hasRawPostParam()
hasRawGetParam()
hasRawCookieParam()
hasParams()
isMissingParams()
getIp()
toLog()
isSSL()
getProtocol()
getDomain()
getDomainWithProtocol()
getDomainOnly()
genFullURLFromURI()
isParamEqual()
isMobile()
isCommandLine()
getUriWithQueryString()
getUri()
getUriWithoutQueryString()
getNumPostParams()
getPostParams()
getBrowser()
getPublicURL()
getNumberInURL()
server()
environment()
getHeaders()
getHeadersAsString()
header()
isJson()
segments()
segment()
path()
setRequestParam()
setPostParam()
setGetParam()
setCookieParam()
setServerParam()
cookies()
isFromIp()
isLocalHost()
getLocalHostIps()
getVisitorCountryCode()
getVisitorCountry()
redirect()
validatePost()
validateGet()
getValidationErrorsForGet()
getValidationErrorsForPost()
validateGetRulesOrDie()
validatePostRulesOrDie()
getId()
hasId()
findId()
redirectToSameUriWithoutQueryString()
getUserAgent()
The Quantum Api Classes
The QM class helper
The QM class helper contains methods accessed in a static form.

It is the preferred way to access the application layer components when outside controllers.

Example:

$output = QM::output();
$output-set('var', $var);

$request = QM::request();
Available methods.

register()
registry()
app()
kernel()
ipt()
client()
output()
smarty()
cookies()
environment()
config()
request()
logger()
session()
throwInvalidParametersIfEmpty()
throwResourceNotFoundIfEmpty()
throwHttpException()
throwCustomApiException()
throwCustomApiExceptionIfEmpty()
shutdown()
getPages()
buildURL()
date()
observe()
observeOnce()
dispatchEvent()
events()
 

The Quantum Api Classes
Quantum\Math
Quantum Provides a powerful Math library.

Algebra
use Quantum\Math\Algebra;

// Greatest common divisor (GCD)
$gcd = Algebra::gcd(8, 12);

// Extended greatest common divisor - gcd(a, b) = a*a' + b*b'
$gcd = Algebra::extendedGcd(12, 8); // returns array [gcd, a', b']

// Least common multiple (LCM)
$lcm = Algebra::lcm(5, 2);

// Factors of an integer
$factors = Algebra::factors(12); // returns [1, 2, 3, 4, 6, 12]

// Quadradic equation
list($a, $b, $c) = [1, 2, -8]; // x² + 2x - 8
list($x₁, $x₂)   = Algebra::quadradic($a, $b, $c);

// Cubic equation
list($a₃, $a₂, $a₁, $a₀) = [2, 9, 3, -4]; // 2x³ + 9x² + 3x -4
list($x₁, $x₂, $x₃)      = Algebra::cubic($a₃, $a₂, $a₁, $a₀);

// Quartic equation
list($a₄, $a₃, $a₂, $a₁, $a₀) = [1, -10, 35, -50, 24]; // z⁴ - 10z³ + 35z² - 50z + 24 = 0
list($z₁, $z₂, $z₃, $z₄)      = Algebra::quartic($a₄, $a₃, $a₂, $a₁, $a₀);
Arithmetic
use Quantum\Math\Arithmetic;

$³√x = Arithmetic::cubeRoot(-8); // -2
$ⁿ√x = Arithmetic::root(81, 4);  // nᵗʰ root (4ᵗʰ): 3

// Sum of digits
$digit_sum    = Arithmetic::digitSum(99);    // 18
$digital_root = Arithmetic::digitalRoot(99); // 9

// Equality of numbers within a tolerance
$x = 0.00000003458;
$y = 0.00000003455;
$ε = 0.0000000001;
$almostEqual = Arithmetic::almostEqual($x, $y, $ε); // true

// Copy sign
$magnitude = 5;
$sign      = -3;
$signed_magnitude = Arithmetic::copySign($magnitude, $sign); // -5
Finance
use Quantum\Math\Finance;

// Financial payment for a loan or annuity with compound interest
$rate          = 0.035 / 12; // 3.5% interest paid at the end of every month
$periods       = 30 * 12;    // 30-year mortgage
$present_value = 265000;     // Mortgage note of $265,000.00
$future_value  = 0;
$beginning     = false;      // Adjust the payment to the beginning or end of the period
$pmt           = Finance::pmt($rate, $periods, $present_value, $future_value, $beginning);

// Interest on a financial payment for a loan or annuity with compound interest.
$period = 1; // First payment period
$ipmt   = Finance::ipmt($rate, $period, $periods, $present_value, $future_value, $beginning);

// Principle on a financial payment for a loan or annuity with compound interest
$ppmt = Finance::ppmt($rate, $period, $periods, $present_value, $future_value = 0, $beginning);

// Number of payment periods of an annuity.
$periods = Finance::periods($rate, $payment, $present_value, $future_value, $beginning);

// Annual Equivalent Rate (AER) of an annual percentage rate (APR)
$nominal = 0.035; // APR 3.5% interest
$periods = 12;    // Compounded monthly
$aer     = Finance::aer($nominal, $periods);

// Annual nominal rate of an annual effective rate (AER)
$nomial = Finance::nominal($aer, $periods);

// Future value for a loan or annuity with compound interest
$payment = 1189.97;
$fv      = Finance::fv($rate, $periods, $payment, $present_value, $beginning)

// Present value for a loan or annuity with compound interest
$pv = Finance::pv($rate, $periods, $payment, $future_value, $beginning)

// Net present value of cash flows
$values = [-1000, 100, 200, 300, 400];
$npv    = Finance::npv($rate, $values);

// Interest rate per period of an annuity
$beginning = false; // Adjust the payment to the beginning or end of the period
$rate      = rate($periods, $payment, $present_value, $future_value, $beginning);

// Internal rate of return
$values = [-100, 50, 40, 30];
$irr    = Finance:irr($values); // Rate of return of an initial investment of $100 with returns of $50, $40, and $30

// Modified internal rate of return
$finance_rate      = 0.05; // 5% financing
$reinvestment_rate = 0.10; // reinvested at 10%
$mirr              = Finance:mirr($values, $finance_rate); // rate of return of an initial investment of $100 at 5% financing with returns of $50, $40, and $30 reinvested at 10%

// Discounted payback of an investment
$values  = [-1000, 100, 200, 300, 400, 500];
$rate    = 0.1;
$payback = Finance::payback($values, $rate); // The payback period of an investment with a $1,000 investment and future returns of $100, $200, $300, $400, $500 and a discount rate of 0.10

// Profitability index
$values              = [-100, 50, 50, 50];
$profitability_index = profitabilityIndex($values, $rate); // The profitability index of an initial $100 investment with future returns of $50, $50, $50 with a 10% discount rate
Functions - Map - Single Array
use Quantum\Math\Functions\Map;

$x = [1, 2, 3, 4];

$sums        = Map\Single::add($x, 2);      // [3, 4, 5, 6]
$differences = Map\Single::subtract($x, 1); // [0, 1, 2, 3]
$products    = Map\Single::multiply($x, 5); // [5, 10, 15, 20]
$quotients   = Map\Single::divide($x, 2);   // [0.5, 1, 1.5, 2]
$x²          = Map\Single::square($x);      // [1, 4, 9, 16]
$x³          = Map\Single::cube($x);        // [1, 8, 27, 64]
$x⁴          = Map\Single::pow($x, 4);      // [1, 16, 81, 256]
$√x          = Map\Single::sqrt($x);        // [1, 1.414, 1.732, 2]
$∣x∣         = Map\Single::abs($x);         // [1, 2, 3, 4]
$maxes       = Map\Single::max($x, 3);      // [3, 3, 3, 4]
$mins        = Map\Single::min($x, 3);      // [1, 2, 3, 3]
$reciprocals = Map\Single::reciprocal($x);  // [1, 1/2, 1/3, 1/4]
Functions - Map - Multiple Arrays
use Quantum\Math\Functions\Map;

$x = [10, 10, 10, 10];
$y = [1,   2,  5, 10];

// Map function against elements of two or more arrays, item by item (by item ...)
$sums        = Map\Multi::add($x, $y);      // [11, 12, 15, 20]
$differences = Map\Multi::subtract($x, $y); // [9, 8, 5, 0]
$products    = Map\Multi::multiply($x, $y); // [10, 20, 50, 100]
$quotients   = Map\Multi::divide($x, $y);   // [10, 5, 2, 1]
$maxes       = Map\Multi::max($x, $y);      // [10, 10, 10, 10]
$mins        = Map\Multi::mins($x, $y);     // [1, 2, 5, 10]

// All functions work on multiple arrays; not limited to just two
$x    = [10, 10, 10, 10];
$y    = [1,   2,  5, 10];
$z    = [4,   5,  6,  7];
$sums = Map\Multi::add($x, $y, $z); // [15, 17, 21, 27]
Functions - Polynomial
use Quantum\Math\Functions\Polynomial;

// Polynomial x² + 2x + 3
$coefficients = [1, 2, 3]
$polynomial   = new Polynomial($coefficients);

// Evaluate for x = 3
$x = 3;
$y = $polynomial($x);  // 18: 3² + 2*3 + 3

// Calculus
$derivative = $polynomial->differentiate();  // Polynomial 2x + 2
$integral   = $polynomial->integrate();      // Polynomial ⅓x³ + x² + 3x

// Arithmetic
$sum        = $polynomial->add($polynomial);       // Polynomial 2x² + 4x + 6
$sum        = $polynomial->add(2);                 // Polynomial x² + 2x + 5
$difference = $polynomial->subtract($polynomial);  // Polynomial 0
$difference = $polynomial->subtract(2);            // Polynomial x² + 2x + 1
$product    = $polynomial->multiply($polynomial);  // Polynomial x⁴ + 4x³ + 10x² + 12x + 9
$product    = $polynomial->multiply(2);            // Polynomial 2x² + 4x + 6
$negated    = $polynomial->negate();               // Polynomial -x² - 2x - 3

// Data
$degree       = $polynomial->getDegree();        // 2
$coefficients = $polynomial->getCoefficients();  // [1, 2, 3]

// String representation
print($polynomial);  // x² + 2x + 3

// Roots
$polynomial = new Polynomial([1, -3, -4]);
$roots      = $polynomial->roots();         // [-1, 4]
Functions - Special Functions
use Quantum\Math\Functions\Special;

// Gamma function Γ(z)
$z = 4;
$Γ = Special::gamma($z);          // Uses gamma definition for integers and half integers; uses Lanczos approximation for real numbers
$Γ = Special::gammaLanczos($z);   // Lanczos approximation
$Γ = Special::gammaStirling($z);  // Stirling approximation

// Incomplete gamma functions - γ(s,t), Γ(s,x)
list($x, $s) = [1, 2];
$γ = Special::lowerIncompleteGamma($x, $s); // same as γ
$γ = Special::γ($x, $s);                    // same as lowerIncompleteGamma
$Γ = Special::upperIncompleteGamma($x, $s);

// Beta function
list($x, $y) = [1, 2];
$β = Special::beta($x, $y); // same as β
$β = Special::β($x, $y);    // same as beta

// Incomplete beta functions
list($x, $a, $b) = [0.4, 2, 3];
$B  = Special::incompleteBeta($x, $a, $b);
$Iₓ = Special::regularizedIncompleteBeta($x, $a, $b);

// Multivariate beta function
$αs = [1, 2, 3];
$β  = Special::multivariateBeta($αs);

// Error function (Gauss error function)
$error = Special::errorFunction(2);              // same as erf
$error = Special::erf(2);                        // same as errorFunction
$error = Special::complementaryErrorFunction(2); // same as erfc
$error = Special::erfc(2);                       // same as complementaryErrorFunction

// Hypergeometric functions
$pFq = Special::generalizedHypergeometric($p, $q, $a, $b, $c, $z);
$₁F₁ = Special::confluentHypergeometric($a, $b, $z);
$₂F₁ = Special::hypergeometric($a, $b, $c, $z);

// Sign function (also known as signum or sgn)
$x    = 4;
$sign = Special::signum($x); // same as sgn
$sign = Special::sgn($x);    // same as signum

// Logistic function (logistic sigmoid function)
$x₀ = 2; // x-value of the sigmoid's midpoint
$L  = 3; // the curve's maximum value
$k  = 4; // the steepness of the curve
$x  = 5;
$logistic = Special::logistic($x₀, $L, $k, $x);

// Sigmoid function
$t = 2;
$sigmoid = Special::sigmoid($t);

// Softmax function
$퐳    = [1, 2, 3, 4, 1, 2, 3];
$σ⟮퐳⟯ⱼ = Special::softmax($퐳);
Information Theory - Entropy
use Quantum\Math\InformationTheory\Entropy;

// Probability distributions
$p = [0.2, 0.5, 0.3];
$q = [0.1, 0.4, 0.5];

// Shannon entropy
$bits  = Entropy::shannonEntropy($p);         // log₂
$nats  = Entropy::shannonNatEntropy($p);      // ln
$harts = Entropy::shannonHartleyEntropy($p);  // log₁₀

// Cross entropy
$H⟮p、q⟯ = Entropy::crossEntropy($p, $q);       // log₂

// Joint entropy
$P⟮x、y⟯ = [1/2, 1/4, 1/4, 0];
H⟮x、y⟯ = Entropy::jointEntropy($P⟮x、y⟯);        // log₂

// Rényi entropy
$α    = 0.5;
$Hₐ⟮X⟯ = Entropy::renyiEntropy($p, $α);         // log₂

// Perplexity
$perplexity = Entropy::perplexity($p);         // log₂
Linear Algebra - Matrix
use Quantum\Math\LinearAlgebra\Matrix;
use Quantum\Math\LinearAlgebra\MatrixFactory;

// Create an m × n matrix from an array of arrays
$matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
];
$A = MatrixFactory::create($matrix);

// Basic matrix data
$array = $A->getMatrix();  // Original array of arrays
$rows  = $A->getM();       // number of rows
$cols  = $A->getN();       // number of columns

// Basic matrix element getters (zero-based indexing)
$row = $A->getRow(2);
$col = $A->getColumn(2);
$Aᵢⱼ = $A->get(2, 2);
$Aᵢⱼ = $A[2][2];

// Row operations
list($mᵢ, $mⱼ, $k) = [1, 2, 5];
$R = $A->rowInterchange($mᵢ, $mⱼ);
$R = $A->rowMultiply($mᵢ, $k);     // Multiply row mᵢ by k
$R = $A->rowAdd($mᵢ, $mⱼ, $k);     // Add k * row mᵢ to row mⱼ
$R = $A->rowExclude($mᵢ);          // Exclude row $mᵢ

// Column operations
list($nᵢ, $nⱼ, $k) = [1, 2, 5];
$R = $A->columnInterchange($nᵢ, $nⱼ);
$R = $A->columnMultiply($nᵢ, $k);     // Multiply column nᵢ by k
$R = $A->columnAdd($nᵢ, $nⱼ, $k);     // Add k * column nᵢ to column nⱼ
$R = $A->columnExclude($nᵢ);          // Exclude column $nᵢ

// Matrix augmentations - return a new Matrix
$⟮A∣B⟯ = $A->augment($B);        // Augment on the right - standard augmentation
$⟮A∣I⟯ = $A->augmentIdentity();  // Augment with the identity matrix
$⟮A∣B⟯ = $A->augmentBelow($B);
$⟮A∣B⟯ = $A->augmentAbove($B);
$⟮B∣A⟯ = $A->augmentLeft($B);

// Matrix arithmetic operations - return a new Matrix
$A＋B = $A->add($B);
$A⊕B  = $A->directSum($B);
$A⊕B  = $A->kroneckerSum($B);
$A−B  = $A->subtract($B);
$AB   = $A->multiply($B);
$２A  = $A->scalarMultiply(2);
$A／2 = $A->scalarDivide(2);
$−A   = $A->negate();
$A∘B  = $A->hadamardProduct($B);
$A⊗B  = $A->kroneckerProduct($B);

// Matrix operations - return a new Matrix
$Aᵀ 　 = $A->transpose();
$D  　 = $A->diagonal();
$A⁻¹   = $A->inverse();
$Mᵢⱼ   = $A->minorMatrix($mᵢ, $nⱼ);        // Square matrix with row mᵢ and column nⱼ removed
$Mk    = $A->leadingPrincipalMinor($k);    // kᵗʰ-order leading principal minor
$CM    = $A->cofactorMatrix();
$B     = $A->meanDeviation();
$S     = $A->covarianceMatrix();
$adj⟮A⟯ = $A->adjugate();
$Mᵢⱼ   = $A->submatrix($mᵢ, $nᵢ, $mⱼ, $nⱼ) // Submatrix of A from row mᵢ, column nᵢ to row mⱼ, column nⱼ
$H     = $A->householder();

// Matrix value operations - return a value
$tr⟮A⟯   = $A->trace();
$|A|    = $a->det();              // Determinant
$Mᵢⱼ    = $A->minor($mᵢ, $nⱼ);    // First minor
$Cᵢⱼ    = $A->cofactor($mᵢ, $nⱼ);
$rank⟮A⟯ = $A->rank();

// Matrix vector operations - return a new Vector
$AB = $A->vectorMultiply($X₁);
$M  = $A->rowSums();
$M  = $A->columnSums();
$M  = $A->rowMeans();
$M  = $A->columnMeans();

// Matrix norms - return a value
$‖A‖₁ = $A->oneNorm();
$‖A‖F = $A->frobeniusNorm(); // Hilbert–Schmidt norm
$‖A‖∞ = $A->infinityNorm();
$max   = $A->maxNorm();

// Matrix reductions
$ref  = $A->ref();   // Matrix in row echelon form
$rref = $A->rref();  // Matrix in reduced row echelon form

// Matrix decompositions
// LU decomposition
$LU = $A->luDecomposition();
$L  = $LU->L;  // lower triangular matrix
$U  = $LU->U;  // upper triangular matrix
$P  = $LU-P;   // permutation matrix

// QR decomposition
$QR = $A->qrDecomposition();
$Q  = $QR->Q;  // orthogonal matrix
$R  = $QR->R;  // upper triangular matrix

// Crout decomposition
$LU = $A->croutDecomposition();
$L  = $LU->L;  // lower triangular matrix
$U  = $LU->U;  // normalized upper triangular matrix

// Cholesky decomposition
$LLᵀ = $A->choleskyDecomposition();
$L   = $LLᵀ->L;   // lower triangular matrix
$LT  = $LLᵀ->LT;  // transpose of lower triangular matrix

// Eigenvalues and eigenvectors
$eigenvalues   = $A->eigenvalues();   // array of eigenvalues
$eigenvecetors = $A->eigenvectors();  // Matrix of eigenvectors

// Solve a linear system of equations: Ax = b
$b = new Vector(1, 2, 3);
$x = $A->solve($b);

// Map a function over each element
$func = function($x) {
    return $x * 2;
};
$R = $A->map($func);  // using closure
$R = $A->map('abs');  // using callable

// Map a function over each row
$array = $A->mapRows('array_reverse');  // using callable returns matrix-like array of arrays
$array = $A->mapRows('array__sum');     // using callable returns array of aggregate calculations

// Matrix comparisons
$bool = $A->isEqual($B);

// Matrix properties - return a bool
$bool = $A->isSquare();
$bool = $A->isSymmetric();
$bool = $A->isSkewSymmetric();
$bool = $A->isSingular();
$bool = $A->isNonsingular();           // Same as isInvertible
$bool = $A->isInvertible();            // Same as isNonsingular
$bool = $A->isPositiveDefinite();
$bool = $A->isPositiveSemidefinite();
$bool = $A->isNegativeDefinite();
$bool = $A->isNegativeSemidefinite();
$bool = $A->isLowerTriangular();
$bool = $A->isUpperTriangular();
$bool = $A->isTriangular();
$bool = $A->isDiagonal();
$bool = $A->isRectangularDiagonal();
$bool = $A->isUpperBidiagonal();
$bool = $A->isLowerBidiagonal();
$bool = $A->isBidiagonal();
$bool = $A->isTridiagonal();
$bool = $A->isUpperHessenberg();
$bool = $A->isLowerHessenberg();
$bool = $A->isOrthogonal();
$bool = $A->isNormal();
$bool = $A->isIdempotent();
$bool = $A->isNilpotent();
$bool = $A->isInvolutory();
$bool = $A->isSignature();
$bool = $A->isRef();
$bool = $A->isRref();

// Other representations of matrix data
$vectors = $A->asVectors();                 // array of column vectors
$D       = $A->getDiagonalElements();       // array of the diagonal elements
$d       = $A->getSuperdiagonalElements();  // array of the superdiagonal elements
$d       = $A->getSubdiagonalElements();    // array of the subdiagonal elements

// String representation - Print a matrix
print($A);
/*
 [1, 2, 3]
 [2, 3, 4]
 [3, 4, 5]
 */

// PHP Predefined Interfaces
$json = json_encode($A); // JsonSerializable
$Aᵢⱼ  = $A[$mᵢ][$nⱼ];    // ArrayAccess
Linear Algebra - Matrix Construction (Factory)
$matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
];

// Matrix factory creates most appropriate matrix
$A = MatrixFactory::create($matrix);

// Matrix factory can create a matrix from an array of column vectors
use Quantum\Math\LinearAlgebra\Vector;
$X₁ = new Vector([1, 4, 7]);
$X₂ = new Vector([2, 5, 8]);
$X₃ = new Vector([3, 6, 9]);
$A  = MatrixFactory::createFromVectors([$X₁, $X₂, $X₃]);

// Specialized matrices
list($m, $n, $k, $angle, $size) = [4, 4, 2, 3.14159, 2];
$identity_matrix                = MatrixFactory::identity($n);                   // Ones on the main diagonal
$zero_matrix                    = MatrixFactory::zero($m, $n);                   // All zeros
$ones_matrix                    = MatrixFactory::one($m, $n);                    // All ones
$eye_matrix                     = MatrixFactory::eye($m, $n, $k);                // Ones (or other value) on the k-th diagonal
$exchange_matrix                = MatrixFactory::exchange($n);                   // Ones on the reverse diagonal
$downshift_permutation_matrix   = MatrixFactory::downshiftPermutation($n);       // Permutation matrix that pushes the components of a vector down one notch with wraparound
$upshift_permutation_matrix     = MatrixFactory::upshiftPermutation($n);         // Permutation matrix that pushes the components of a vector up one notch with wraparound
$diagonal_matrix                = MatrixFactory::diagonal([1, 2, 3]);            // 3 x 3 diagonal matrix with zeros above and below the diagonal
$hilbert_matrix                 = MatrixFactory::hilbert($n);                    // Square matrix with entries being the unit fractions
$vandermonde_matrix             = MatrixFactory::vandermonde([1, 2, 3], 4);      // 4 x 3 Vandermonde matrix
$random_matrix                  = MatrixFactory::random($m, $n);                 // m x n matrix of random integers
$givens_matrix                  = MatrixFactory::givens($m, $n, $angle, $size);  // givens rotation matrix
Linear Algebra - Vector
use Quantum\Math\LinearAlgebra\Vector;

// Vector
$A = new Vector([1, 2]);
$B = new Vector([2, 4]);

// Basic vector data
$array = $A->getVector();
$n     = $A->getN();           // number of elements
$M     = $A->asColumnMatrix(); // Vector as an nx1 matrix
$M     = $A->asRowMatrix();    // Vector as a 1xn matrix

// Basic vector elements (zero-based indexing)
$item = $A->get(1);

// Vector numeric operations - return a value
$sum  = $A->sum();
$│A│  = $A->length();           // same as l2Norm
$A⋅B  = $A->dotProduct($B);     // same as innerProduct
$A⋅B  = $A->innerProduct($B);   // same as dotProduct
$A⊥⋅B = $A->perpDotProduct($B);

// Vector arithmetic operations - return a Vector
$A＋B  = $A->add($B);
$A−B   = $A->subtract($B);
$A×B   = $A->multiply($B);
$A／B  = $A->divide($B);
$kA    = $A->scalarMultiply($k);
$A／k  = $A->scalarDivide($k);

// Vector operations - return a Vector or Matrix
$A⨂B  = $A->outerProduct($B);  // Same as direct product
$AB    = $A->directProduct($B); // Same as outer product
$AxB   = $A->crossProduct($B);
$A⨂B   = $A->kroneckerProduct($B);
$Â     = $A->normalize();
$A⊥    = $A->perpendicular();
$projᵇA = $A->projection($B);   // projection of A onto B
$perpᵇA = $A->perp($B);         // perpendicular of A on B

// Vector norms - return a value
$l₁norm = $A->l1Norm();
$l²norm = $A->l2Norm();
$pnorm  = $A->pNorm();
$max    = $A->maxNorm();

// String representation
print($A);  // [1, 2]

// PHP standard interfaces
$n    = count($A);                // Countable
$json = json_encode($A);          // JsonSerializable
$Aᵢ   = $A[$i];                   // ArrayAccess
foreach ($A as $element) { ... }  // Iterator
Number - Complex Numbers
use Quantum\Math\Number\Complex;

list($r, $i) = [2, 4];
$complex     = new Complex($r, $i);

// Accessors
$r = $complex->r;
$i = $complex->i;

// Unary functions
$conjugate     = $complex->complexConjugate();
$│c│           = $complex->abs();     // absolute value (modulus)
$arg⟮c⟯         = $complex->arg();     // argument (phase)
$√c            = $complex->sqrt();    // positive square root
list($z₁, $z₂) = $complex->roots();
$c⁻¹           = $complex->inverse();
$−c            = $complex->negate();
$polar         = $complex->polarForm();

// Binary functions
$c＋c = $complex->add($complex);
$c−c  = $complex->subtract($complex);
$c×c  = $complex->multiply($complex);
$c／c = $complex->divide($complex);

// Other functions
$bool   = $complex->equals($complex);
$string = (string) $complex;
Number - Rational Numbers
use Quantum\Math\Number\Rational;

$whole       = 0;
$numerator   = 2;
$denominator = 3;

$rational = new Rational($whole, $numerator, $denominator); // ²/₃

// Unary functions
$│rational│ = $rational->abs();

// Binary functions
$sum      = $rational->add($rational);
$diff     = $rational->subtract($rational);
$product  = $rational->multiply($rational);
$quotient = $rational->divide($rational);

// Other functions
$bool   = $rational->equals($rational);
$float  = $rational->toFloat();
$string = (string) $rational;
Number Theory - Integers
use Quantum\Math\NumberTheory\Integer;

$n = 225;

// Prime factorization
$factors = Integer::primeFactorization($n);

// Perfect Number
$bool = Integer::isPerfectNumber($n);

// Perfect powers
$bool        = Integer::isPerfectPower($n);
list($m, $k) = Integer::perfectPower($n);

// Coprime
$bool = Integer::coprime(4, 35);

// Even and odd
$bool = Integer::isEven($n);
$bool = Integer::isOdd($n);
Numerical Analysis - Interpolation
use Quantum\Math\NumericalAnalysis\Interpolation;

// Interpolation is a method of constructing new data points with the range
// of a discrete set of known data points.
// Each integration method can take input in two ways:
//  1) As a set of points (inputs and outputs of a function)
//  2) As a callback function, and the number of function evaluations to
//     perform on an interval between a start and end point.

// Input as a set of points
$points = [[0, 1], [1, 4], [2, 9], [3, 16]];

// Input as a callback function
$f⟮x⟯ = function ($x) {
    return $x**2 + 2 * $x + 1;
};
list($start, $end, $n) = [0, 3, 4];

// Lagrange Polynomial
// Returns a function p(x) of x
$p = Interpolation\LagrangePolynomial::interpolate($points);                // input as a set of points
$p = Interpolation\LagrangePolynomial::interpolate($f⟮x⟯, $start, $end, $n); // input as a callback function

$p(0) // 1
$p(3) // 16

// Nevilles Method
// More accurate than Lagrange Polynomial Interpolation given the same input
// Returns the evaluation of the interpolating polynomial at the $target point
$target = 2;
$result = Interpolation\NevillesMethod::interpolate($target, $points);                // input as a set of points
$result = Interpolation\NevillesMethod::interpolate($target, $f⟮x⟯, $start, $end, $n); // input as a callback function

// Newton Polynomial (Forward)
// Returns a function p(x) of x
$p = Interpolation\NewtonPolynomialForward::interpolate($points);                // input as a set of points
$p = Interpolation\NewtonPolynomialForward::interpolate($f⟮x⟯, $start, $end, $n); // input as a callback function

$p(0) // 1
$p(3) // 16

// Natural Cubic Spline
// Returns a piecewise polynomial p(x)
$p = Interpolation\NaturalCubicSpline::interpolate($points);                // input as a set of points
$p = Interpolation\NaturalCubicSpline::interpolate($f⟮x⟯, $start, $end, $n); // input as a callback function

$p(0) // 1
$p(3) // 16

// Clamped Cubic Spline
// Returns a piecewise polynomial p(x)

// Input as a set of points
$points = [[0, 1, 0], [1, 4, -1], [2, 9, 4], [3, 16, 0]];

// Input as a callback function
$f⟮x⟯ = function ($x) {
    return $x**2 + 2 * $x + 1;
};
$f’⟮x⟯ = function ($x) {
    return 2*$x + 2;
};
list($start, $end, $n) = [0, 3, 4];

$p = Interpolation\ClampedCubicSpline::interpolate($points);                // input as a set of points
$p = Interpolation\ClampedCubicSpline::interpolate($f⟮x⟯, $f’⟮x⟯, $start, $end, $n); // input as a callback function

$p(0) // 1
$p(3) // 16
Numerical Analysis - Numerical Differentiation
use Quantum\Math\NumericalAnalysis\NumericalDifferentiation;

// Numerical Differentiation approximates the derivative of a function.
// Each Differentiation method can take input in two ways:
//  1) As a set of points (inputs and outputs of a function)
//  2) As a callback function, and the number of function evaluations to
//     perform on an interval between a start and end point.

// Input as a callback function
$f⟮x⟯ = function ($x) {
    return $x**2 + 2 * $x + 1;
};

// Three Point Formula
// Returns an approximation for the derivative of our input at our target

// Input as a set of points
$points = [[0, 1], [1, 4], [2, 9]];

$target = 0;
list($start, $end, $n) = [0, 2, 3];
$derivative = NumericalDifferentiation\ThreePointFormula::differentiate($target, $points);                // input as a set of points
$derivative = NumericalDifferentiation\ThreePointFormula::differentiate($target, $f⟮x⟯, $start, $end, $n); // input as a callback function

// Five Point Formula
// Returns an approximation for the derivative of our input at our target

// Input as a set of points
$points = [[0, 1], [1, 4], [2, 9], [3, 16], [4, 25]];

$target = 0;
list($start, $end, $n) = [0, 4, 5];
$derivative = NumericalDifferentiation\FivePointFormula::differentiate($target, $points);                // input as a set of points
$derivative = NumericalDifferentiation\FivePointFormula::differentiate($target, $f⟮x⟯, $start, $end, $n); // input as a callback function

// Second Derivative Midpoint Formula
// Returns an approximation for the second derivative of our input at our target

// Input as a set of points
$points = [[0, 1], [1, 4], [2, 9];

$target = 1;
list($start, $end, $n) = [0, 2, 3];
$derivative = NumericalDifferentiation\SecondDerivativeMidpointFormula::differentiate($target, $points);                // input as a set of points
$derivative = NumericalDifferentiation\SecondDerivativeMidpointFormula::differentiate($target, $f⟮x⟯, $start, $end, $n); // input as a callback function
Numerical Analysis - Numerical Integration
use Quantum\Math\NumericalAnalysis\NumericalIntegration;

// Numerical integration approximates the definite integral of a function.
// Each integration method can take input in two ways:
//  1) As a set of points (inputs and outputs of a function)
//  2) As a callback function, and the number of function evaluations to
//     perform on an interval between a start and end point.

// Trapezoidal Rule (closed Newton-Cotes formula)
$points = [[0, 1], [1, 4], [2, 9], [3, 16]];
$∫f⟮x⟯dx = NumericalIntegration\TrapezoidalRule::approximate($points); // input as a set of points

$f⟮x⟯ = function ($x) {
    return $x**2 + 2 * $x + 1;
};
list($start, $end, $n) = [0, 3, 4];
$∫f⟮x⟯dx = NumericalIntegration\TrapezoidalRule::approximate($f⟮x⟯, $start, $end, $n); // input as a callback function

// Simpsons Rule (closed Newton-Cotes formula)
$points = [[0, 1], [1, 4], [2, 9], [3, 16], [4,3]];
$∫f⟮x⟯dx = NumericalIntegration\SimpsonsRule::approximate($points); // input as a set of points

$f⟮x⟯ = function ($x) {
    return $x**2 + 2 * $x + 1;
};
list($start, $end, $n) = [0, 3, 5];
$∫f⟮x⟯dx = NumericalIntegration\SimpsonsRule::approximate($f⟮x⟯, $start, $end, $n); // input as a callback function

// Simpsons 3/8 Rule (closed Newton-Cotes formula)
$points = [[0, 1], [1, 4], [2, 9], [3, 16]];
$∫f⟮x⟯dx = NumericalIntegration\SimpsonsThreeEighthsRule::approximate($points); // input as a set of points

$f⟮x⟯ = function ($x) {
    return $x**2 + 2 * $x + 1;
};
list($start, $end, $n) = [0, 3, 5];
$∫f⟮x⟯dx = NumericalIntegration\SimpsonsThreeEighthsRule::approximate($f⟮x⟯, $start, $end, $n); // input as a callback function

// Booles Rule (closed Newton-Cotes formula)
$points = [[0, 1], [1, 4], [2, 9], [3, 16], [4, 25]];
$∫f⟮x⟯dx = NumericalIntegration\BoolesRule::approximate($points); // input as a set of points

$f⟮x⟯ = function ($x) {
    return $x**3 + 2 * $x + 1;
};
list($start, $end, $n) = [0, 4, 5];
$∫f⟮x⟯dx = NumericalIntegration\BoolesRuleRule::approximate($f⟮x⟯, $start, $end, $n); // input as a callback function

// Rectangle Method (open Newton-Cotes formula)
$points = [[0, 1], [1, 4], [2, 9], [3, 16]];
$∫f⟮x⟯dx = NumericalIntegration\RectangleMethod::approximate($points); // input as a set of points

$f⟮x⟯ = function ($x) {
    return $x**2 + 2 * $x + 1;
};
list($start, $end, $n) = [0, 3, 4];
$∫f⟮x⟯dx = NumericalIntegration\RectangleMethod::approximate($f⟮x⟯, $start, $end, $n); // input as a callback function

// Midpoint Rule (open Newton-Cotes formula)
$points = [[0, 1], [1, 4], [2, 9], [3, 16]];
$∫f⟮x⟯dx = NumericalIntegration\MidpointRule::approximate($points); // input as a set of points

$f⟮x⟯ = function ($x) {
    return $x**2 + 2 * $x + 1;
};
list($start, $end, $n) = [0, 3, 4];
$∫f⟮x⟯dx = NumericalIntegration\MidpointRule::approximate($f⟮x⟯, $start, $end, $n); // input as a callback function
Numerical Analysis - Root Finding
use Quantum\Math\NumericalAnalysis\RootFinding;

// Root-finding methods solve for a root of a polynomial.

// f(x) = x⁴ + 8x³ -13x² -92x + 96
$f⟮x⟯ = function($x) {
    return $x**4 + 8 * $x**3 - 13 * $x**2 - 92 * $x + 96;
};

// Newton's Method
$args     = [-4.1];  // Parameters to pass to callback function (initial guess, other parameters)
$target   = 0;       // Value of f(x) we a trying to solve for
$tol      = 0.00001; // Tolerance; how close to the actual solution we would like
$position = 0;       // Which element in the $args array will be changed; also serves as initial guess. Defaults to 0.
$x        = RootFinding\NewtonsMethod::solve($f⟮x⟯, $args, $target, $tol, $position); // Solve for x where f(x) = $target

// Secant Method
$p₀  = -1;      // First initial approximation
$p₁  = 2;       // Second initial approximation
$tol = 0.00001; // Tolerance; how close to the actual solution we would like
$x   = RootFinding\SecantMethod::solve($f⟮x⟯, $p₀, $p₁, $tol); // Solve for x where f(x) = 0

// Bisection Method
$a   = 2;       // The start of the interval which contains a root
$b   = 5;       // The end of the interval which contains a root
$tol = 0.00001; // Tolerance; how close to the actual solution we would like
$x   = RootFinding\BisectionMethod::solve($f⟮x⟯, $a, $b, $tol); // Solve for x where f(x) = 0

// Fixed-Point Iteration
// f(x) = x⁴ + 8x³ -13x² -92x + 96
// Rewrite f(x) = 0 as (x⁴ + 8x³ -13x² + 96)/92 = x
// Thus, g(x) = (x⁴ + 8x³ -13x² + 96)/92
$g⟮x⟯ = function($x) {
    return ($x**4 + 8 * $x**3 - 13 * $x**2 + 96)/92;
};
$a   = 0;       // The start of the interval which contains a root
$b   = 2;       // The end of the interval which contains a root
$p   = 0;       // The initial guess for our root
$tol = 0.00001; // Tolerance; how close to the actual solution we would like
$x   = RootFinding\FixedPointIteration::solve($g⟮x⟯, $a, $b, $p, $tol); // Solve for x where f(x) = 0
Probability - Combinatorics
use Quantum\Math\Probability\Combinatorics;

list($n, $x, $k) = [10, 3, 4];

// Factorials
$n！  = Combinatorics::factorial($n);
$n‼︎   = Combinatorics::doubleFactorial($n);
$x⁽ⁿ⁾ = Combinatorics::risingFactorial($x, $n);
$x₍ᵢ₎ = Combinatorics::fallingFactorial($x, $n);
$！n  = Combinatorics::subfactorial($n);

// Permutations
$nPn = Combinatorics::permutations($n);     // Permutations of n things, taken n at a time (same as factorial)
$nPk = Combinatorics::permutations($n, $k); // Permutations of n things, taking only k of them

// Combinations
$nCk  = Combinatorics::combinations($n, $k);                            // n choose k without repetition
$nC′k = Combinatorics::combinations($n, $k, Combinatorics::REPETITION); // n choose k with repetition (REPETITION const = true)

// Central binomial coefficient
$cbc = Combinatorics::centralBinomialCoefficient($n);

// Catalan number
$Cn = Combinatorics::catalanNumber($n);

// Lah number
$L⟮n、k⟯ = Combinatorics::lahNumber($n, $k)

// Multinomial coefficient
$groups    = [5, 2, 3];
$divisions = Combinatorics::multinomial($groups);
Probability - Continuous Distributions
use Quantum\Math\Probability\Distribution\Continuous;

$p = 0.1;

// Beta distribution
$α      = 1; // shape parameter
$β      = 1; // shape parameter
$x      = 2;
$beta   = new Continuous\Beta($α, $β);
$pdf    = $beta->pdf($x);
$cdf    = $beta->cdf($x);
$icdf   = $beta->inverse($p);
$μ      = $beta->mean();
$median = $beta->median();
$mode   = $beta->mode();
$σ²     = $beta->variance();

// Cauchy distribution
$x₀     = 2; // location parameter
$γ      = 3; // scale parameter
$x      = 1;
$cauchy = new Continuous\Cauchy(x₀, γ);
$pdf    = $cauchy->pdf(x);
$cdf    = $cauchy->cdf(x);
$icdf   = $cauchy->inverse($p);
$μ      = $cauchy->mean();
$median = $cauchy->median();
$mode   = $cauchy->mode();

// χ²-distribution (Chi-Squared)
$k      = 2; // degrees of freedom
$x      = 1;
$χ²     = new Continuous\ChiSquared($k);
$pdf    = $χ²->pdf($x);
$cdf    = $χ²->cdf($x);
$μ      = $χ²->mean($x);
$median = $χ²->median();
$mode   = $χ²->mode();
$σ²     = $χ²->variance();

// Dirac delta distribution
$x     = 1;
$dirac = new Continuous\DiracDelta();
$pdf   = $dirac->pdf($x);
$cdf   = $dirac->cdf($x);
$icdf  = $dirac->inverse($p);
$μ     = $dirac->mean();

// Exponential distribution
$λ           = 1; // rate parameter
$x           = 2;
$exponential = new Continuous\Exponential($λ);
$pdf         = $exponential->pdf($x);
$cdf         = $exponential->cdf($x);
$icdf        = $exponential->inverse($p);
$μ           = $exponential->mean();
$median      = $exponential->median();
$σ²          = $exponential->variance();

// F-distribution
$d₁   = 3; // degree of freedom v1
$d₂   = 4; // degree of freedom v2
$x    = 2;
$f    = new Continuous\F($d₁, $d₂);
$pdf  = $f->pdf($x);
$cdf  = $f->cdf($x);
$μ    = $f->mean();
$mode = $f->mode();
$σ²   = $f->variance();

// Gamma distribution
$k      = 2; // shape parameter
$θ      = 3; // scale parameter
$x      = 4;
$gamma  = new Continuous\Gamma($k, $θ);
$pdf    = $gamma->pdf($x);
$cdf    = $gamma->cdf($x);
$μ      = $gamma->mean();
$median = $gamma->median();
$mode   = $gamma->mode();
$σ²     = $gamma->variance();

// Laplace distribution
$μ       = 1;   // location parameter
$b       = 1.5; // scale parameter (diversity)
$x       = 1;
$laplace = new Continuous\Laplace($μ, $b);
$pdf     = $laplace->pdf($x);
$cdf     = $laplace->cdf($x);
$icdf    = $laplace->inverse($p);
$μ       = $laplace->mean();
$median  = $laplace->median();
$mode    = $laplace->mode();
$σ²      = $laplace->variance();

// Logistic distribution
$μ        = 2;   // location parameter
$s        = 1.5; // scale parameter
$x        = 3;
$logistic = new Continuous\Logistic($μ, $s);
$pdf      = $logistic->pdf($x);
$cdf      = $logistic->cdf($x);
$icdf     = $logistic->inverse($p);
$μ        = $logistic->mean();
$median   = $logistic->median();
$mode     = $logistic->mode();
$σ²       = $logisitic->variance();

// Log-logistic distribution (Fisk distribution)
$α           = 1; // scale parameter
$β           = 1; // shape parameter
$x           = 2;
$logLogistic = new Continuous\LogLogistic($α, $β);
$pdf         = $logLogistic->pdf($x);
$cdf         = $logLogistic->cdf($x);
$icdf        = $logLogistic->inverse($p);
$μ           = $logLogistic->mean();
$median      = $logLogistic->median();
$mode        = $logLogistic->mode();
$σ²          = $logLogistic->variance();

// Log-normal distribution
$μ         = 6;   // scale parameter
$σ         = 2;   // location parameter
$x         = 4.3;
$logNormal = new Continuous\LogNormal($μ, $σ);
$pdf       = $logNormal->pdf($x);
$cdf       = $logNormal->cdf($x);
$icdf      = $logNormal->inverse($p);
$μ         = $logNormal->mean();
$median    = $logNormal->median();
$mode      = $logNormal->mode();
$σ²        = $logNormal->variance();

// Noncentral T distribution
$ν            = 50; // degrees of freedom
$μ            = 10; // noncentrality parameter
$x            = 8;
$noncenetralT = new Continuous\NoncentralT($ν, $μ);
$pdf          = $noncenetralT->pdf($x);
$cdf          = $noncenetralT->cdf($x);
$μ            = $noncenetralT->mean();

// Normal distribution
$σ      = 1;
$μ      = 0;
$x      = 2;
$normal = new Continuous\Normal($μ, $σ);
$pdf    = $normal->pdf($x);
$cdf    = $normal->cdf($x);
$icdf   = $normal->inverse($p);
$μ      = $normal->mean();
$median = $normal->median();
$mode   = $normal->mode();
$σ²     = $normal->variance();

// Pareto distribution
$a      = 1; // shape parameter
$b      = 1; // scale parameter
$x      = 2;
$pareto = new Continuous\Pareto($a, $b);
$pdf    = $pareto->pdf($x);
$cdf    = $pareto->cdf($x);
$icdf   = $pareto->inverse($p);
$μ      = $pareto->mean();
$median = $pareto->median();
$mode   = $pareto->mode();
$σ²     = $pareto->variance();

// Standard normal distribution
$z              = 2;
$standardNormal = new Continuous\StandardNormal();
$pdf            = $standardNormal->pdf($z);
$cdf            = $standardNormal->cdf($z);
$icdf           = $standardNormal->inverse($p);
$μ              = $standardNormal->mean();
$median         = $standardNormal->median();
$mode           = $standardNormal->mode();
$σ²             = $standardNormal->variance();

// Student's t-distribution
$ν        = 3;   // degrees of freedom
$p        = 0.4; // proportion of area
$x        = 2;
$studentT = new Continuous\StudentT::pdf($ν);
$pdf      = $studentT->pdf($x);
$cdf      = $studentT->cdf($x);
$t        = $studentT->inverse2Tails($p);  // t such that the area greater than t and the area beneath -t is p
$μ        = $studentT->mean();
$median   = $studentT->median();
$mode     = $studentT->mode();
$σ²       = $studentT->variance();

// Uniform distribution
$a       = 1; // lower boundary of the distribution
$b       = 4; // upper boundary of the distribution
$x       = 2;
$uniform = new Continuous\Uniform($a, $b);
$pdf     = $uniform->pdf($x);
$cdf     = $uniform->cdf($x);
$μ       = $uniform->mean();
$median  = $uniform->median();
$mode    = $uniform->mode();
$σ²      = $uniform->variance();

// Weibull distribution
$k       = 1; // shape parameter
$λ       = 2; // scale parameter
$x       = 2;
$weibull = new Continuous\Weibull($k, $λ);
$pdf     = $weibull->pdf($x);
$cdf     = $weibull->cdf($x);
$icdf    = $weibull->inverse($p);
$μ       = $weibull->mean();
$median  = $weibull->median();
$mode    = $weibull->mode();

// Other CDFs - All continuous distributions - Replace {$distribution} with desired distribution.
$between = $distribution->between($x₁, $x₂);  // Probability of being between two points, x₁ and x₂
$outside = $distribution->outside($x₁, $x);   // Probability of being between below x₁ and above x₂
$above   = $distribution->above($x);          // Probability of being above x to ∞

// Random Number Generator
$random  = $distribution->rand();  // A random number with a given distribution
Probability - Discrete Distributions
use Quantum\Math\Probability\Distribution\Discrete;

// Bernoulli distribution (special case of binomial where n = 1)
$p         = 0.3;
$k         = 0;
$bernoulli = new Discrete\Bernoulli($p);
$pmf       = $bernoulli->pmf($k);
$cdf       = $bernoulli->cdf($k);
$μ         = $bernoulli->mean();
$median    = $bernoulli->median();
$mode      = $bernoulli->mode();
$σ²        = $bernoulli->variance();

// Binomial distribution
$n        = 2;   // number of events
$p        = 0.5; // probability of success
$r        = 1;   // number of successful events
$binomial = new Discrete\Binomial($n, $p);
$pmf      = $binomial->pmf($r);
$cdf      = $binomial->cdf($r);
$μ        = $binomial->mean();
$σ²       = $binomial->variance();

// Categorical distribution
$k             = 3;                                    // number of categories
$probabilities = ['a' => 0.3, 'b' => 0.2, 'c' => 0.5]; // probabilities for categorices a, b, and c
$categorical   = new Discrete\Categorical($k, $probabilities);
$pmf_a         = $categorical->pmf('a');
$mode          = $categorical->mode();

// Geometric distribution (failures before the first success)
$p         = 0.5; // success probability
$k         = 2;   // number of trials
$geometric = new Discrete\Geometric($p);
$pmf       = $geometric->pmf($k);
$cdf       = $geometric->cdf($k);
$μ         = $geometric->mean();
$median    = $geometric->median();
$mode      = $geometric->mode();
$σ²        = $geometric->variance();

// Hypergeometric distribution
$N        = 50; // population size
$K        = 5;  // number of success states in the population
$n        = 10; // number of draws
$k        = 4;  // number of observed successes
$hypergeo = new Discrete\Hypergeometric($N, $K, $n);
$pmf      = $hypergeo->pmf($k);
$cdf      = $hypergeo->cdf($k);
$μ        = $hypergeo->mean();
$mode     = $hypergeo->mode();
$σ²       = $hypergeo->variance();

// Negative binomial distribution (Pascal)
$r                = 1;   // number of failures until the experiment is stopped
$P                = 0.5; // probability of success on an individual trial
$x                = 2;   // number of successes
$negativeBinomial = new Discrete\NegativeBinomial($r, $p);
$pmf              = $negativeBinomial->pmf($x);
$cdf              = $negativeBinomial->cdf($x);
$μ                = $negativeBinomial->mean();
$mode             = $negativeBinomial->mode();
$σ²               = $negativeBinomial->variance();

// Pascal distribution (Negative binomial)
$r      = 1;   // number of failures until the experiment is stopped
$P      = 0.5; // probability of success on an individual trial
$x      = 2;   // number of successes
$pascal = new Discrete\Pascal($r, $p);
$pmf    = $pascal->pmf($x);
$cdf    = $pascal->cdf($x);
$μ      = $pascal->mean();
$mode   = $pascal->mode();
$σ²     = $pascal->variance();

// Poisson distribution
$λ       = 2; // average number of successful events per interval
$k       = 3; // events in the interval
$poisson = new Discrete\Poisson($λ);
$pmf     = $poisson->pmf($k);
$cdf     = $poisson->cdf($k);
$μ       = $poisson->mean();
$median  = $poisson->median();
$mode    = $poisson->mode();
$σ²      = $poisson->variance();

// Shifted geometric distribution (probability to get one success)
$p                = 0.5; // success probability
$k                = 2;   // number of trials
$shiftedGeometric = new Discrete\ShiftedGeometric($p);
$pmf              = $shiftedGeometric->pmf($k);
$cdf              = $shiftedGeometric->cdf($k);
$μ                = $shiftedGeometric->mean();
$median           = $shiftedGeometric->median();
$mode             = $shiftedGeometric->mode();
$σ²               = $shiftedGeometric->variance();

// Uniform distribution
$a       = 1; // lower boundary of the distribution
$b       = 4; // upper boundary of the distribution
$k       = 2; // percentile
$uniform = new Discrete\Uniform($a, $b);
$pmf     = $uniform->pmf();
$cdf     = $uniform->cdf($k);
$μ       = $uniform->mean();
$median  = $uniform->median();
$σ²      = $uniform->variance();
Probability - Multivariate Distributions
use Quantum\Math\Probability\Distribution\Multivariate;

// Dirichlet distribution
$αs        = [1, 2, 3];
$xs        = [0.07255081, 0.27811903, 0.64933016];
$dirichlet = new Multivariate\Dirichlet($αs);
$pdf       = $dirichlet->pdf($xs);

// Normal distribution
$μ      = [1, 1.1];
$∑      = MatrixFactory::create([
    [1, 0],
    [0, 1],
]);
$X      = [0.7, 1.4];
$normal = new Multivariate\Normal($μ, $∑);
$pdf    = $normal->pdf($X);

// Multinomial distribution
$frequencies   = [7, 2, 3];
$probabilities = [0.40, 0.35, 0.25];
$multinomial   = new Multivariate\Multinomial($probabilities);
$pmf           = $multinomial->pmf($frequencies);
Probability - Distribution Tables
use Quantum\Math\Probability\Distribution\Table;

// Provided solely for completeness' sake.
// It is statistics tradition to provide these tables.
// Quantum\Math has dynamic distribution CDF functions you can use instead.

// Standard Normal Table (Z Table)
$table       = Table\StandardNormal::Z_SCORES;
$probability = $table[1.5][0];                 // Value for Z of 1.50

// t Distribution Tables
$table   = Table\TDistribution::ONE_SIDED_CONFIDENCE_LEVEL;
$table   = Table\TDistribution::TWO_SIDED_CONFIDENCE_LEVEL;
$ν       = 5;  // degrees of freedom
$cl      = 99; // confidence level
$t       = $table[$ν][$cl];

// t Distribution Tables
$table = Table\TDistribution::ONE_SIDED_ALPHA;
$table = Table\TDistribution::TWO_SIDED_ALPHA;
$ν     = 5;     // degrees of freedom
$α     = 0.001; // alpha value
$t     = $table[$ν][$α];

// χ² Distribution Table
$table = Table\ChiSquared::CHI_SQUARED_SCORES;
$df    = 2;    // degrees of freedom
$p     = 0.05; // P value
$χ²    = $table[$df][$p];
Sequences - Basic
use Quantum\Math\Sequence\Basic;

$n = 5; // Number of elements in the sequence

// Arithmetic progression
$d           = 2;  // Difference between the elements of the sequence
$a₁          = 1;  // Starting number for the sequence
$progression = Basic::arithmeticProgression($n, $d, $a₁);
// [1, 3, 5, 7, 9] - Indexed from 1

// Geometric progression (arⁿ⁻¹)
$a           = 2; // Scalar value
$r           = 3; // Common ratio
$progression = Basic::geometricProgression($n, $a, $r);
// [2(3)⁰, 2(3)¹, 2(3)², 2(3)³] = [2, 6, 18, 54] - Indexed from 1

// Square numbers (n²)
$squares = Basic::squareNumber($n);
// [0², 1², 2², 3², 4²] = [0, 1, 4, 9, 16] - Indexed from 0

// Cubic numbers (n³)
$cubes = Basic::cubicNumber($n);
// [0³, 1³, 2³, 3³, 4³] = [0, 1, 8, 27, 64] - Indexed from 0

// Powers of 2 (2ⁿ)
$po2 = Basic::powersOfTwo($n);
// [2⁰, 2¹, 2², 2³, 2⁴] = [1,  2,  4,  8,  16] - Indexed from 0

// Powers of 10 (10ⁿ)
$po10 = Basic::powersOfTen($n);
// [10⁰, 10¹, 10², 10³,  10⁴] = [1, 10, 100, 1000, 10000] - Indexed from 0

// Factorial (n!)
$fact = Basic::factorial($n);
// [0!, 1!, 2!, 3!, 4!] = [1,  1,  2,  6,  24] - Indexed from 0

// Digit sum
$digit_sum = Basic::digitSum($n);
// [0, 1, 2, 3, 4] - Indexed from 0

// Digital root
$digit_root = Basic::digitalRoot($n);
// [0, 1, 2, 3, 4] - Indexed from 0
Sequences - Advanced
use Quantum\Math\Sequence\Advanced;

$n = 6; // Number of elements in the sequence

// Fibonacci (Fᵢ = Fᵢ₋₁ + Fᵢ₋₂)
$fib = Advanced::fibonacci($n);
// [0, 1, 1, 2, 3, 5] - Indexed from 0

// Lucas numbers
$lucas = Advanced::lucasNumber($n);
// [2, 1, 3, 4, 7, 11] - Indexed from 0

// Pell numbers
$pell = Advanced::pellNumber($n);
// [0, 1, 2, 5, 12, 29] - Indexed from 0

// Triangular numbers (figurate number)
$triangles = Advanced::triangularNumber($n);
// [1, 3, 6, 10, 15, 21] - Indexed from 1

// Pentagonal numbers (figurate number)
$pentagons = Advanced::pentagonalNumber($n);
// [1, 5, 12, 22, 35, 51] - Indexed from 1

// Hexagonal numbers (figurate number)
$hexagons = Advanced::hexagonalNumber($n);
// [1, 6, 15, 28, 45, 66] - Indexed from 1

// Heptagonal numbers (figurate number)
$hexagons = Advanced::heptagonalNumber($n);
// [1, 4, 7, 13, 18, 27] - Indexed from 1

// Look-and-say sequence (describe the previous term!)
$look_and_say = Advanced::lookAndSay($n);
// ['1', '11', '21', '1211', '111221', '312211'] - Indexed from 1

// Lazy caterer's sequence (central polygonal numbers)
$lazy_caterer = Advanced::lazyCaterers($n);
// [1, 2, 4, 7, 11, 16] - Indexed from 0

// Magic squares series (magic constants; magic sums)
$magic_squares = Advanced::magicSquares($n);
// [0, 1, 5, 15, 34, 65] - Indexed from 0

// Perfect numbers
$perfect_numbers = Advanced::perfectNumbers($n);
// [6, 28, 496, 8128, 33550336, 8589869056] - Indexed from 0

// Perfect powers sequence
$perfect_powers = Advanced::perfectPowers($n);
// [4, 8, 9, 16, 25, 27] - Indexed from 0

// Not perfect powers sequence
$not_perfect_powers = Advanced::notPerfectPowers($n);
// [2, 3, 5, 6, 7, 10] - Indexed from 0

// Prime numbers up to n (n is not the number of elements in the sequence)
$primes = Advanced::primesUpTo(30);
// [2, 3, 5, 7, 11, 13, 17, 19, 23, 29] - Indexed from 0
Sequences - Non-Integer
use Quantum\Math\Sequence\NonInteger;

$n = 4; // Number of elements in the sequence

// Harmonic sequence
$harmonic_sequence = NonInteger::harmonic($n);
// [1, 3/2, 11/6, 25/12] - Indexed from 1

// Hyperharmonic sequence
$p = 2;
$hyperharmonic_sequence = NonInteger::hyperharmonic($n, $p);
// [1, 5/4, 49/36, 205/144] - Indexed from 1
Set Theory
use Quantum\Math\SetTheory\Set;
use Quantum\Math\SetTheory\ImmutableSet;

// Sets and immutable sets
$A = new Set([1, 2, 3]);          // Can add and remove members
$B = new ImmutableSet([3, 4, 5]); // Cannot modify set once created

// Basic set data
$set         = $A->asArray();
$cardinality = $A->length();
$bool        = $A->isEmpty();

// Set membership
$true = $A->isMember(2);
$true = $A->isNotMember(8);

// Add and remove members
$A->add(4);
$A->add(new Set(['a', 'b']));
$A->addMulti([5, 6, 7]);
$A->remove(7);
$A->removeMulti([5, 6]);
$A->clear();

// Set properties against other sets - return boolean
$bool = $A->isDisjoint($B);
$bool = $A->isSubset($B);         // A ⊆ B
$bool = $A->isProperSubset($B);   // A ⊆ B & A ≠ B
$bool = $A->isSuperset($B);       // A ⊇ B
$bool = $A->isProperSuperset($B); // A ⊇ B & A ≠ B

// Set operations with other sets - return a new Set
$A∪B  = $A->union($B);
$A∩B  = $A->intersect($B);
$A＼B = $A->difference($B);          // relative complement
$AΔB  = $A->symmetricDifference($B);
$A×B  = $A->cartesianProduct($B);

// Other set operations
$P⟮A⟯ = $A->powerSet();
$C   = $A->copy();

// Print a set
print($A); // Set{1, 2, 3, 4, Set{a, b}}

// PHP Interfaces
$n = count($A);                 // Countable
foreach ($A as $member) { ... } // Iterator

// Fluent interface
$A->add(5)->add(6)->remove(4)->addMulti([7, 8, 9]);
Statistics - ANOVA
use Quantum\Math\Statistics\ANOVA;

// One-way ANOVA
$sample1 = [1, 2, 3];
$sample2 = [3, 4, 5];
$sample3 = [5, 6, 7];
   ⋮            ⋮

$anova = ANOVA::oneWay($sample1, $sample2, $sample3);
print_r($anova);
/* Array (
    [ANOVA] => Array (             // ANOVA hypothesis test summary data
            [treatment] => Array (
                    [SS] => 24     // Sum of squares (between)
                    [df] => 2      // Degrees of freedom
                    [MS] => 12     // Mean squares
                    [F]  => 12     // Test statistic
                    [P]  => 0.008  // P value
                )
            [error] => Array (
                    [SS] => 6      // Sum of squares (within)
                    [df] => 6      // Degrees of freedom
                    [MS] => 1      // Mean squares
                )
            [total] => Array (
                    [SS] => 30     // Sum of squares (total)
                    [df] => 8      // Degrees of freedom
                )
        )
    [total_summary] => Array (     // Total summary data
            [n]        => 9
            [sum]      => 36
            [mean]     => 4
            [SS]       => 174
            [variance] => 3.75
            [sd]       => 1.9364916731037
            [sem]      => 0.6454972243679
        )
    [data_summary] => Array (      // Data summary (each input sample)
            [0] => Array ([n] => 3 [sum] => 6  [mean] => 2 [SS] => 14  [variance] => 1 [sd] => 1 [sem] => 0.57735026918963)
            [1] => Array ([n] => 3 [sum] => 12 [mean] => 4 [SS] => 50  [variance] => 1 [sd] => 1 [sem] => 0.57735026918963)
            [2] => Array ([n] => 3 [sum] => 18 [mean] => 6 [SS] => 110 [variance] => 1 [sd] => 1 [sem] => 0.57735026918963)
        )
) */

// Two-way ANOVA
/*        | Factor B₁ | Factor B₂ | Factor B₃ | ⋯
Factor A₁ |  4, 6, 8  |  6, 6, 9  |  8, 9, 13 | ⋯
Factor A₂ |  4, 8, 9  | 7, 10, 13 | 12, 14, 16| ⋯
    ⋮           ⋮           ⋮           ⋮         */
$factorA₁ = [
  [4, 6, 8],    // Factor B₁
  [6, 6, 9],    // Factor B₂
  [8, 9, 13],   // Factor B₃
];
$factorA₂ = [
  [4, 8, 9],    // Factor B₁
  [7, 10, 13],  // Factor B₂
  [12, 14, 16], // Factor B₃
];
       ⋮

$anova = ANOVA::twoWay($factorA₁, $factorA₂);
print_r($anova);
/* Array (
    [ANOVA] => Array (          // ANOVA hypothesis test summary data
            [factorA] => Array (
                    [SS] => 32                 // Sum of squares
                    [df] => 1                  // Degrees of freedom
                    [MS] => 32                 // Mean squares
                    [F]  => 5.6470588235294    // Test statistic
                    [P]  => 0.034994350619895  // P value
                )
            [factorB] => Array (
                    [SS] => 93                 // Sum of squares
                    [df] => 2                  // Degrees of freedom
                    [MS] => 46.5               // Mean squares
                    [F]  => 8.2058823529412    // Test statistic
                    [P]  => 0.0056767297582031 // P value
                )
            [interaction] => Array (
                    [SS] => 7                  // Sum of squares
                    [df] => 2                  // Degrees of freedom
                    [MS] => 3.5                // Mean squares
                    [F]  => 0.61764705882353   // Test statistic
                    [P]  => 0.5555023440712    // P value
                )
            [error] => Array (
                    [SS] => 68                 // Sum of squares (within)
                    [df] => 12                 // Degrees of freedom
                    [MS] => 5.6666666666667    // Mean squares
                )
            [total] => Array (
                    [SS] => 200                // Sum of squares (total)
                    [df] => 17                 // Degrees of freedom
                )
        )
    [total_summary] => Array (    // Total summary data
            [n]        => 18
            [sum]      => 162
            [mean]     => 9
            [SS]       => 1658
            [variance] => 11.764705882353
            [sd]       => 3.4299717028502
            [sem]      => 0.80845208345444
        )
    [summary_factorA]     => Array ( ... )   // Summary data of factor A
    [summary_factorB]     => Array ( ... )   // Summary data of factor B
    [summary_interaction] => Array ( ... )   // Summary data of interactions of factors A and B
) */
Statistics - Averages
use Quantum\Math\Statistics\Average;

$numbers = [13, 18, 13, 14, 13, 16, 14, 21, 13];

// Mean, median, mode
$mean   = Average::mean($numbers);
$median = Average::median($numbers);
$mode   = Average::mode($numbers); // Returns an array — may be multimodal

// Weighted mean
$weights       = [12, 1, 23, 6, 12, 26, 21, 12, 1];
$weighted_mean = Average::weightedMean($numbers, $weights)

// Other means of a list of numbers
$geometric_mean      = Average::geometricMean($numbers);
$harmonic_mean       = Average::harmonicMean($numbers);
$contraharmonic_mean = Average::contraharmonicMean($numbers);
$quadratic_mean      = Average::quadraticMean($numbers);  // same as rootMeanSquare
$root_mean_square    = Average::rootMeanSquare($numbers); // same as quadraticMean
$trimean             = Average::trimean($numbers);
$interquartile_mean  = Average::interquartileMean($numbers); // same as iqm
$interquartile_mean  = Average::iqm($numbers);               // same as interquartileMean
$cubic_mean          = Average::cubicMean($numbers);

// Truncated mean (trimmed mean)
$trim_percent   = 25;
$truncated_mean = Average::truncatedMean($numbers, $trim_percent);

// Generalized mean (power mean)
$p                = 2;
$generalized_mean = Average::generalizedMean($numbers, $p); // same as powerMean
$power_mean       = Average::powerMean($numbers, $p);       // same as generalizedMean

// Lehmer mean
$p           = 3;
$lehmer_mean = Average::lehmerMean($numbers, $p);

// Moving averages
$n       = 3;
$weights = [3, 2, 1];
$SMA     = Average::simpleMovingAverage($numbers, $n);             // 3 n-point moving average
$CMA     = Average::cumulativeMovingAverage($numbers);
$WMA     = Average::weightedMovingAverage($numbers, $n, $weights);
$EPA     = Average::exponentialMovingAverage($numbers, $n);

// Means of two numbers
list($x, $y) = [24, 6];
$agm           = Average::arithmeticGeometricMean($x, $y); // same as agm
$agm           = Average::agm($x, $y);                     // same as arithmeticGeometricMean
$log_mean      = Average::logarithmicMean($x, $y);
$heronian_mean = Average::heronianMean($x, $y);
$identric_mean = Average::identricMean($x, $y);

// Averages report
$averages = Average::describe($numbers);
print_r($averages);
/* Array (
    [mean]                => 15
    [median]              => 14
    [mode]                => Array ( [0] => 13 )
    [geometric_mean]      => 14.789726414533
    [harmonic_mean]       => 14.605077399381
    [contraharmonic_mean] => 15.474074074074
    [quadratic_mean]      => 15.235193176035
    [trimean]             => 14.5
    [iqm]                 => 14
    [cubic_mean]          => 15.492307432707
) */
Statistics - Circular
use Quantum\Math\Statistics\Circular;

$angles = [1.51269877, 1.07723915, 0.81992282];

$θ = Circular::mean($angles);
$R = Circular::resultantLength($angles);
$ρ = Circular::meanResultantLength($angles);
$V = Circular::variance($angles);
$ν = Circular::standardDeviation($angles);

// Descriptive circular statistics report
$stats = Circular::describe($angles);
print_r($stats);
/* Array (
    [n]                     => 3
    [mean]                  => 1.1354043006436
    [resultant_length]      => 2.8786207547493
    [mean_resultant_length] => 0.9595402515831
    [variance]              => 0.040459748416901
    [sd]                    => 0.28740568481722
); */
Statistics - Correlation
use Quantum\Math\Statistics\Correlation;

$X = [1, 2, 3, 4, 5];
$Y = [2, 3, 4, 4, 6];

// Covariance
$σxy = Correlation::covariance($X, $Y);  // Has optional parameter to set population (defaults to sample covariance)

// Weighted covariance
$w    = [2, 3, 1, 1, 5];
$σxyw = Correlation::weightedCovariance($X, $Y, $w);

// r - Pearson product-moment correlation coefficient (Pearson's r)
$r = Correlation::r($X, $Y);  // Has optional parameter to set population (defaults to sample correlation coefficient)

// Weighted correlation coefficient
$rw = Correlation::weightedCorrelationCoefficient($X, $Y, $w);

// R² - Coefficient of determination
$R² = Correlation::r2($X, $Y);  // Has optional parameter to set population (defaults to sample coefficient of determination)

// τ - Kendall rank correlation coefficient (Kendall's tau)
$τ = Correlation::kendallsTau($X, $Y);

// ρ - Spearman's rank correlation coefficient (Spearman's rho)
$ρ = Correlation::spearmansRho($X, $Y);

// Descriptive correlation report
$stats = Correlation::describe($X, $Y);
print_r($stats);
/* Array (
    [cov] => 2.25
    [r]   => 0.95940322360025
    [r2]  => 0.92045454545455
    [tau] => 0.94868329805051
    [rho] => 0.975
) */

// Confidence ellipse - create an ellipse surrounding the data at a specified standard deviation
$sd           = 1;
$num_points   = 11; // Optional argument specifying number of points of the ellipse
$ellipse_data = Correlation::confidenceEllipse($X, $Y, $sd, $num_points);

Statistics - Descriptive
use Quantum\Math\Statistics\Descriptive;

$numbers = [13, 18, 13, 14, 13, 16, 14, 21, 13];

// Range and midrange
$range    = Descriptive::range($numbers);
$midrange = Descriptive::midrange($numbers);

// Variance (population and sample)
$σ² = Descriptive::populationVariance($numbers); // n degrees of freedom
$S² = Descriptive::sampleVariance($numbers);     // n - 1 degrees of freedom

// Variance (Custom degrees of freedom)
$df = 5;                                    // degrees of freedom
$S² = Descriptive::variance($numbers, $df); // can specify custom degrees of freedom

// Weighted sample variance
$weights = [0.1, 0.2, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1];
$σ²w     = Descriptive::weightedSampleVariance($numbers, $weights, $biased = false);

// Standard deviation (For a sample; uses sample variance)
$σ = Descriptive::sd($numbers);                // same as standardDeviation;
$σ = Descriptive::standardDeviation($numbers); // same as sd;

// SD+ (Standard deviation for a population; uses population variance)
$SD＋ = Descriptive::sd($numbers, Descriptive::POPULATION); // POPULATION constant = true
$SD＋ = Descriptive::standardDeviation($numbers, true);     // same as sd with POPULATION constant

// Coefficient of variation (cᵥ)
$cᵥ = Descriptive::coefficientOfVariation($numbers);

// MAD - mean/median absolute deviations
$mean_mad   = Descriptive::meanAbsoluteDeviation($numbers);
$median_mad = Descriptive::medianAbsoluteDeviation($numbers);

// Quartiles (inclusive and exclusive methods)
// [0% => 13, Q1 => 13, Q2 => 14, Q3 => 17, 100% => 21, IQR => 4]
$quartiles = Descriptive::quartiles($numbers);          // Has optional parameter to specify method. Default is Exclusive
$quartiles = Descriptive::quartilesExclusive($numbers);
$quartiles = Descriptive::quartilesInclusive($numbers);

// IQR - Interquartile range
$IQR = Descriptive::interquartileRange($numbers); // Same as IQR; has optional parameter to specify quartile method.
$IQR = Descriptive::iqr($numbers);                // Same as interquartileRange; has optional parameter to specify quartile method.

// Percentiles
$twentieth_percentile    = Descriptive::percentile($numbers, 20);
$ninety_fifth_percentile = Descriptive::percentile($numbers, 95);

// Midhinge
$midhinge = Descriptive::midhinge($numbers);

// Describe a list of numbers - descriptive stats report
$stats = Descriptive::describe($numbers); // Has optional parameter to set population or sample calculations
print_r($stats);
/* Array (
    [n]          => 9
    [min]        => 13
    [max]        => 21
    [mean]       => 15
    [median]     => 14
    [mode]       => Array ( [0] => 13 )
    [range]      => 8
    [midrange]   => 17
    [variance]   => 8
    [sd]         => 2.8284271247462
    [cv]         => 0.18856180831641
    [mean_mad]   => 2.2222222222222
    [median_mad] => 1
    [quartiles]  => Array (
            [0%]   => 13
            [Q1]   => 13
            [Q2]   => 14
            [Q3]   => 17
            [100%] => 21
            [IQR]  => 4
        )
    [midhinge]   => 15
    [skewness]   => 1.4915533665654
    [ses]        => 0.71713716560064
    [kurtosis]   => 0.1728515625
    [sek]        => 1.3997084244475
    [sem]        => 0.94280904158206
    [ci_95]      => Array (
            [ci]          => 1.8478680091392
            [lower_bound] => 13.152131990861
            [upper_bound] => 16.847868009139
        )
    [ci_99]      => Array (
            [ci]          => 2.4285158135783
            [lower_bound] => 12.571484186422
            [upper_bound] => 17.428515813578
        )
) */

// Five number summary - five most important sample percentiles
$summary = Descriptive::fiveNumberSummary($numbers);
// [min, Q1, median, Q3, max]
Statistics - Distance and Divergence
use Quantum\Math\Statistics\Distance;

// Probability distributions
$p = [0.2, 0.5, 0.3];
$q = [0.1, 0.4, 0.5];

// Distances
$DB⟮p、q⟯ = Distance::bhattacharyyaDistance($p, $q);
$H⟮p、q⟯  = Distance::hellingerDistance($p, $q);

// Mahalanobis distance
$x    = new Matrix([[6], [5]]);
$data = new Matrix([
    [4, 4, 5, 2, 3, 6, 9, 7, 4, 5],
    [3, 7, 5, 7, 9, 5, 6, 2, 2, 7],
]);
$otherData = new Matrix([
    [4, 4, 5, 2, 3, 6, 9, 7, 4, 5],
    [3, 7, 5, 7, 9, 5, 6, 2, 2, 7],
]);
$y = new Matrix([[2], [2]]);
$D = Distance::Mahalanobis($x, $data);          // Mahalanobis distance from x to the centroid of the data.
$D = Distance::Mahalanobis($x, $data, $y);      // Mahalanobis distance between $x and $y using the data.
$D = Distance::Mahalanobis($data, $otherData);  // Mahalanobis distance between the centroids of two sets of data.

// Divergences
$Dkl⟮P‖Q⟯ = Distance::kullbackLeiblerDivergence($p, $q);
$JSD⟮P‖Q⟯ = Distance::jensenShannonDivergence($p, $q);
Statistics - Distributions
use Quantum\Math\Statistics\Distribution;

$grades = ['A', 'A', 'B', 'B', 'B', 'B', 'C', 'C', 'D', 'F'];

// Frequency distributions (frequency and relative frequency)
$frequencies          = Distribution::frequency($grades);         // [ A => 2,   B => 4,   C => 2,   D => 1,   F => 1   ]
$relative_frequencies = Distribution::relativeFrequency($grades); // [ A => 0.2, B => 0.4, C => 0.2, D => 0.1, F => 0.1 ]

// Cumulative frequency distributions (cumulative and cumulative relative)
$cumulative_frequencies          = Distribution::cumulativeFrequency($grades);         // [ A => 2,   B => 6,   C => 8,   D => 9,   F => 10  ]
$cumulative_relative_frequencies = Distribution::cumulativeRelativeFrequency($grades); // [ A => 0.2, B => 0.6, C => 0.8, D => 0.9, F => 1   ]

// Stem and leaf plot
// Return value is array where keys are the stems, values are the leaves
$values             = [44, 46, 47, 49, 63, 64, 66, 68, 68, 72, 72, 75, 76, 81, 84, 88, 106];
$stem_and_leaf_plot = Distribution::stemAndLeafPlot($values);
// [4 => [4, 6, 7, 9], 5 => [], 6 => [3, 4, 6, 8, 8], 7 => [2, 2, 5, 6], 8 => [1, 4, 8], 9 => [], 10 => [6]]

// Optional second parameter will print stem and leaf plot to STDOUT
Distribution::stemAndLeafPlot($values, Distribution::PRINT);
/*
 4 | 4 6 7 9
 5 |
 6 | 3 4 6 8 8
 7 | 2 2 5 6
 8 | 1 4 8
 9 |
10 | 6
*/
Statistics - Effect Size
use Quantum\Math\Statistics\EffectSize;

$SSt = 24;  // Sum of squares treatment
$SSE = 300; // Sum of squares error
$SST = 600; // Sum of squares total
$dft = 1;   // Degrees of freedom treatment
$MSE = 18;  // Mean squares error

// η² - Eta-squared
$η²  = EffectSize::etaSquared($SSt, $SST);
$η²p = EffectSize::partialEtaSquared($SSt, $SSE);

// ω² - Omega-squared
$ω² = EffectSize::omegaSquared($SSt, $dft, $SST, $MSE);

// Cohen's ƒ²
$ƒ² = EffectSize::cohensF($η²);
$ƒ² = EffectSize::cohensF($ω²);
$ƒ² = EffectSize::cohensF($R²);

// Cohen's q
list($r₁, $r₂) = [0.1, 0.2];
$q = EffectSize::cohensQ($r₁, $r₂);

// Cohen's d
list($μ₁, $σ₁) = [6.7, 1.2];
list($μ₂, $σ₂) = [6, 1];
$d = EffectSize::cohensD($μ₁, $μ₂, $σ₁, $σ₂);

// Hedges' g
list($μ₁, $σ₁, $n₁) = [6.7, 1.2, 15];
list($μ₂, $σ₂, $n₂) = [6, 1, 15];
$g = EffectSize::hedgesG($μ₁, $μ₂, $σ₁, $σ₂, $n₁, $n₂);

// Glass' Δ
$Δ = EffectSize::glassDelta($μ₁, $μ₂, $σ₂);
Statistics - Experiments
use Quantum\Math\Statistics\Experiment;

$a = 28;   // Exposed and event present
$b = 129;  // Exposed and event absent
$c = 4;    // Non-exposed and event present
$d = 133;  // Non-exposed and event absent

// Risk ratio (relative risk) - RR
$RR = Experiment::riskRatio($a, $b, $c, $d);
// ['RR' => 6.1083, 'ci_lower_bound' => 2.1976, 'ci_upper_bound' => 16.9784, 'p' => 0.0005]

// Odds ratio (OR)
$OR = Experiment::oddsRatio($a, $b, $c, $d);
// ['OR' => 7.2171, 'ci_lower_bound' => 2.4624, 'ci_upper_bound' => 21.1522, 'p' => 0.0003]

// Likelihood ratios (positive and negative)
$LL = Experiment::likelihoodRatio($a, $b, $c, $d);
// ['LL+' => 7.4444, 'LL-' => 0.3626]

$sensitivity = 0.67;
$specificity = 0.91;
$LL          = Experiment::likelihoodRatioSS($sensitivity, $specificity);
Statistics - Kernel Density Estimation
use Quantum\Math\Statistics\KernelDensityEstimation

$data = [-2.76, -1.09, -0.5, -0.15, 0.22, 0.69, 1.34, 1.75];
$x    = 0.5;

// Density estimator with default bandwidth (normal distribution approximation) and kernel function (standard normal)
$kde     = new KernelDensityEstimation($data);
$density = $kde->evaluate($x)

// Custom bandwidth
$h = 0.1;
$kde->setBandwidth($h);

// Library of built-in kernel functions
$kde->setKernelFunction(KernelDensityEstimation::STANDARD_NORMAL);
$kde->setKernelFunction(KernelDensityEstimation::NORMAL);
$kde->setKernelFunction(KernelDensityEstimation::UNIFORM);
$kde->setKernelFunction(KernelDensityEstimation::TRIANGULAR);
$kde->setKernelFunction(KernelDensityEstimation::EPANECHNIKOV);
$kde->setKernelFunction(KernelDensityEstimation::TRICUBE);

// Set custom kernel function (user-provided callable)
$kernel = function ($x) {
  if (abs($x) > 1) {
      return 0;
  } else {
      return 70 / 81 * ((1 - abs($x) ** 3) ** 3);
  }
};
$kde->setKernelFunction($kernel);

// All customization optionally can be done in the constructor
$kde = new KernelDesnsityEstimation($data, $h, $kernel);
Statistics - Multivariate - Principal Component Analysis
use Quantum\Math\Statistics\Multivariate\PCA;
use Quantum\Math\LinearAlgebra\MatrixFactory;

// Given
$matrix = MatrixFactory::create($data);  // observations of possibly correlated variables
$center = true;                          // do mean centering of data
$scale  = true;                          // do standardization of data

// Build a principal component analysis model to explore
$model = new PCA($matrix, $center, $scale);

// Scores and loadings of the PCA model
$scores      = $model->getScores();       // Matrix of transformed standardized data with the loadings matrix
$loadings    = $model->getLoadings();     // Matrix of unit eigenvectors of the correlation matrix
$eigenvalues = $model->getEigenvalues();  // Vector of eigenvalues of components

// Residuals, limits, critical values and more
$R²         = $model->getR2();           // array of R² values
$cumR²      = $model->getCumR2();        // array of cummulative R² values
$Q          = $model->getQResiduals();   // Matrix of Q residuals
$T²         = $model->getT2Distances();  // Matrix of T² distances
$T²Critical = $model->getCriticalT2();   // array of critical limits of T²
$QCritical  = $model->getCriticalQ();    // array of critical limits of Q
Statistics - Outlier
use Quantum\Math\Statistics\Outlier;

$data = [199.31, 199.53, 200.19, 200.82, 201.92, 201.95, 202.18, 245.57];
$n    = 8;    // size of data
$훼    = 0.05; // significance level

// Grubb's test - two sided test
$grubbsStatistic = Outlier::grubbsStatistic($data, Outlier::TWO_SIDED);
$criticalValue   = Outlier::grubbsCriticalValue($훼, $n, Outlier::TWO_SIDED);

// Grubbs' test - one sided test of minimum value
$grubbsStatistic = Outlier::grubbsStatistic($data, Outlier::ONE_SIDED_LOWER);
$criticalValue   = Outlier::grubbsCriticalValue($훼, $n, Outlier::ONE_SIDED);

// Grubbs' test - one sided test of maximum value
$grubbsStatistic = Outlier::grubbsStatistic($data, Outlier::ONE_SIDED_UPPER);
$criticalValue   = Outlier::grubbsCriticalValue($훼, $n, Outlier::ONE_SIDED);
Statistics - Random Variables
use Quantum\Math\Statistics\RandomVariable;

$X = [1, 2, 3, 4];
$Y = [2, 3, 4, 5];

// Central moment (nth moment)
$second_central_moment = RandomVariable::centralMoment($X, 2);
$third_central_moment  = RandomVariable::centralMoment($X, 3);

// Skewness (population and sample)
$skewness = RandomVariable::skewness($X);            // general method of calculating skewness
$skewness = RandomVariable::populationSkewness($X);  // similar to Excel's SKEW.P
$skewness = RandomVariable::sampleSkewness($X);      // similar to Excel's SKEW
$SES      = RandomVariable::ses(count($X));          // standard error of skewness

// Kurtosis (excess)
$kurtosis    = RandomVariable::kurtosis($X);
$platykurtic = RandomVariable::isPlatykurtic($X); // true if kurtosis is less than zero
$leptokurtic = RandomVariable::isLeptokurtic($X); // true if kurtosis is greater than zero
$mesokurtic  = RandomVariable::isMesokurtic($X);  // true if kurtosis is zero
$SEK         = RandomVariable::sek(count($X));    // standard error of kurtosis

// Standard error of the mean (SEM)
$sem = RandomVariable::standardErrorOfTheMean($X); // same as sem
$sem = RandomVariable::sem($X);                    // same as standardErrorOfTheMean

// Confidence interval
$μ  = 90; // sample mean
$n  = 9;  // sample size
$σ  = 36; // standard deviation
$cl = 99; // confidence level
$ci = RandomVariable::confidenceInterval($μ, $n, $σ, $cl); // Array( [ci] => 30.91, [lower_bound] => 59.09, [upper_bound] => 120.91 )
Statistics - Regressions
use Quantum\Math\Statistics\Regression;

$points = [[1,2], [2,3], [4,5], [5,7], [6,8]];

// Simple linear regression (least squares method)
$regression = new Regression\Linear($points);
$parameters = $regression->getParameters();          // [m => 1.2209302325581, b => 0.6046511627907]
$equation   = $regression->getEquation();            // y = 1.2209302325581x + 0.6046511627907
$y          = $regression->evaluate(5);              // Evaluate for y at x = 5 using regression equation
$ci         = $regression->ci(5, 0.5);               // Confidence interval for x = 5 with p-value of 0.5
$pi         = $regression->pi(5, 0.5);               // Prediction interval for x = 5 with p-value of 0.5; Optional number of trials parameter.
$Ŷ          = $regression->yHat();
$r          = $regression->r();                      // same as correlationCoefficient
$r²         = $regression->r2();                     // same as coefficientOfDetermination
$se         = $regression->standardErrors();         // [m => se(m), b => se(b)]
$t          = $regression->tValues();                // [m => t, b => t]
$p          = $regression->tProbability();           // [m => p, b => p]
$F          = $regression->fStatistic();
$p          = $regression->fProbability();
$h          = $regression->leverages();
$e          = $regression->residuals();
$D          = $regression->cooksD();
$DFFITS     = $regression->dffits();
$SStot      = $regression->sumOfSquaresTotal();
$SSreg      = $regression->sumOfSquaresRegression();
$SSres      = $regression->sumOfSquaresResidual();
$MSR        = $regression->meanSquareRegression();
$MSE        = $regression->meanSquareResidual();
$MSTO       = $regression->meanSquareTotal();
$error      = $regression->errorSd();                // Standard error of the residuals
$V          = $regression->regressionVariance();
$n          = $regression->getSampleSize();          // 5
$points     = $regression->getPoints();              // [[1,2], [2,3], [4,5], [5,7], [6,8]]
$xs         = $regression->getXs();                  // [1, 2, 4, 5, 6]
$ys         = $regression->getYs();                  // [2, 3, 5, 7, 8]
$ν          = $regression->degreesOfFreedom();

// Linear regression through a fixed point (least squares method)
$force_point = [0,0];
$regression  = new Regression\LinearThroughPoint($points, $force_point);
$parameters  = $regression->getParameters();
$equation    = $regression->getEquation();
$y           = $regression->evaluate(5);
$Ŷ           = $regression->yHat();
$r           = $regression->r();
$r²          = $regression->r2();
 ⋮                     ⋮

// Theil–Sen estimator (Sen's slope estimator, Kendall–Theil robust line)
$regression  = new Regression\TheilSen($points);
$parameters  = $regression->getParameters();
$equation    = $regression->getEquation();
$y           = $regression->evaluate(5);
 ⋮                     ⋮

// Use Lineweaver-Burk linearization to fit data to the Michaelis–Menten model: y = (V * x) / (K + x)
$regression  = new Regression\LineweaverBurk($points);
$parameters  = $regression->getParameters();  // [V, K]
$equation    = $regression->getEquation();    // y = Vx / (K + x)
$y           = $regression->evaluate(5);
 ⋮                     ⋮

// Use Hanes-Woolf linearization to fit data to the Michaelis–Menten model: y = (V * x) / (K + x)
$regression  = new Regression\HanesWoolf($points);
$parameters  = $regression->getParameters();  // [V, K]
$equation    = $regression->getEquation();    // y = Vx / (K + x)
$y           = $regression->evaluate(5);
 ⋮                     ⋮

// Power law regression - power curve (least squares fitting)
$regression = new Regression\PowerLaw($points);
$parameters = $regression->getParameters();   // [a => 56.483375436574, b => 0.26415375648621]
$equation   = $regression->getEquation();     // y = 56.483375436574x^0.26415375648621
$y          = $regression->evaluate(5);
 ⋮                     ⋮

// LOESS - Locally Weighted Scatterplot Smoothing (Local regression)
$α          = 1/3;                         // Smoothness parameter
$λ          = 1;                           // Order of the polynomial fit
$regression = new Regression\LOESS($points, $α, $λ);
$y          = $regression->evaluate(5);
$Ŷ          = $regression->yHat();
 ⋮                     ⋮
Statistics - Significance Testing
use Quantum\Math\Statistics\Significance;

// Z test - One sample (z and p values)
$Hₐ = 20;   // Alternate hypothesis (M Sample mean)
$n  = 200;  // Sample size
$H₀ = 19.2; // Null hypothesis (μ Population mean)
$σ  = 6;    // SD of population (Standard error of the mean)
$z  = Significance:zTest($Hₐ, $n, $H₀, $σ);           // Same as zTestOneSample
$z  = Significance:zTestOneSample($Hₐ, $n, $H₀, $σ);  // Same as zTest
/* [
  'z'  => 1.88562, // Z score
  'p1' => 0.02938, // one-tailed p value
  'p2' => 0.0593,  // two-tailed p value
] */

// Z test - Two samples (z and p values)
$μ₁ = 27;   // Sample mean of population 1
$μ₂ = 33;   // Sample mean of population 2
$n₁ = 75;   // Sample size of population 1
$n₂ = 50;   // Sample size of population 2
$σ₁ = 14.1; // Standard deviation of sample mean 1
$σ₂ = 9.5;  // Standard deviation of sample mean 2
$z  = Significance::zTestTwoSample($μ₁, $μ₂, $n₁, $n₂, $σ₁, $σ₂);
/* [
  'z'  => -2.36868418147285,  // z score
  'p1' => 0.00893,            // one-tailed p value
  'p2' => 0.0179,             // two-tailed p value
] */

// Z score
$M = 8; // Sample mean
$μ = 7; // Population mean
$σ = 1; // Population SD
$z = Significance::zScore($M, $μ, $σ);

// T test - One sample (from sample data)
$a     = [3, 4, 4, 5, 5, 5, 6, 6, 7, 8]; // Data set
$H₀    = 300;                            // Null hypothesis (μ₀ Population mean)
$tTest = Significance::tTest($a, $H₀)
print_r($tTest);
/* Array (
    [t]    => 0.42320736951516  // t score
    [df]   => 9                 // degrees of freedom
    [p1]   => 0.34103867713806  // one-tailed p value
    [p2]   => 0.68207735427613  // two-tailed p value
    [mean] => 5.3               // sample mean
    [sd]   => 1.4944341180973   // standard deviation
) */

// T test - One sample (from summary data)
$Hₐ    = 280; // Alternate hypothesis (M Sample mean)
$s     = 50;  // Standard deviation of sample
$n     = 15;  // Sample size
$H₀    = 300; // Null hypothesis (μ₀ Population mean)
$tTest = Significance::tTestOneSampleFromSummaryData($Hₐ, $s, $n, $H₀);
print_r($tTest);
/* Array (
    [t]    => -1.549193338483    // t score
    [df]   => 14                 // degreees of freedom
    [p1]   => 0.071820000122611  // one-tailed p value
    [p2]   => 0.14364000024522   // two-tailed p value
    [mean] => 280                // sample mean
    [sd]   => 50                 // standard deviation
) */

// T test - Two samples (from sample data)
$x₁    = [27.5, 21.0, 19.0, 23.6, 17.0, 17.9, 16.9, 20.1, 21.9, 22.6, 23.1, 19.6, 19.0, 21.7, 21.4];
$x₂    = [27.1, 22.0, 20.8, 23.4, 23.4, 23.5, 25.8, 22.0, 24.8, 20.2, 21.9, 22.1, 22.9, 20.5, 24.4];
$tTest = Significance::tTest($x₁, $x₂);
print_r($tTest);
/* Array (
    [t]     => -2.4553600286929   // t score
    [df]    => 24.988527070145    // degrees of freedom
    [p1]    => 0.010688914613979  // one-tailed p value
    [p2]    => 0.021377829227958  // two-tailed p value
    [mean1] => 20.82              // mean of sample x₁
    [mean2] => 22.98667           // mean of sample x₂
    [sd1]   => 2.804894           // standard deviation of x₁
    [sd2]   => 1.952605           // standard deviation of x₂
) */

// T test - Two samples (from summary data)
$μ₁    = 42.14; // Sample mean of population 1
$μ₂    = 43.23; // Sample mean of population 2
$n₁    = 10;    // Sample size of population 1
$n₂    = 10;    // Sample size of population 2
$σ₁    = 0.683; // Standard deviation of sample mean 1
$σ₂    = 0.750; // Standard deviation of sample mean 2
$tTest = Significance::tTestTwoSampleFromSummaryData($μ₁, $μ₂, $n₁, $n₂, $σ₁, $σ₂);
print_r($tTest);
/* Array (
   [t] => -3.3972305988708     // t score
   [df] => 17.847298548027     // degrees of freedom
   [p1] => 0.0016211251126198  // one-tailed p value
   [p2] => 0.0032422502252396  // two-tailed p value
   [mean1] => 42.14
   [mean2] => 43.23
   [sd1] => 0.6834553
   [sd2] => 0.7498889
] */

// T score
$Hₐ = 280; // Alternate hypothesis (M Sample mean)
$s  = 50;  // SD of sample
$n  = 15;  // Sample size
$H₀ = 300; // Null hypothesis (μ₀ Population mean)
$t  = Significance::tScore($Hₐ, $s, $n, $H);

// χ² test (chi-squared goodness of fit test)
$observed = [4, 6, 17, 16, 8, 9];
$expected = [10, 10, 10, 10, 10, 10];
$χ²       = Significance::chiSquaredTest($observed, $expected);
// ['chi-square' => 14.2, 'p' => 0.014388]
Trigonometry
use Quantum\Math\Trigonometry;

$n      = 9;
$points = Trigonometry::unitCircle($n); // Produce n number of points along the unit circle
Credit for most of the math library is for Mark Rogoyski. -MIT License-

The Kernel
The Kernel
The Kernel
The Quantum Kernel is the primary component of the Quantum Environment.

It is created by the quantum.php bootstrap sequence.

When created it will inject the basic dependencies in itself and since they are single instances become available to the global system.

The Kernel uses the Quantum Api Framework Classes.

The Kernel constructor is:

/**
     * Kernel constructor.
     */
    function __construct()
    {
        Profiler::start("Kernel::__construct");

        $this->request = Request::getInstance();

        $this->config = Config::getInstance();

        $this->ipt = InternalPathResolver::getInstance();

        $this->autoloader = Autoloader::getInstance();

        $this->session = Session::getInstance();

        $this->output = Output::getInstance();

        Profiler::stop("Kernel::__construct");

    }
Once the kernel is created the request, config, internal path resolver, autoloader, session and output are completely ready to be used in the global environment.

Users working on the application layer should not be exposed to the Kernel and should prefer to use components as described in the application layer documents.

The Kernel
Dependencies
The primary dependencies used by the Kernel are called from the constructor.

/**
     * Kernel constructor.
     */
    function __construct()
    {
        Profiler::start("Kernel::__construct");

        $this->request = Request::getInstance();

        $this->config = Config::getInstance();

        $this->ipt = InternalPathResolver::getInstance();

        $this->autoloader = Autoloader::getInstance();

        $this->session = Session::getInstance();

        $this->output = Output::getInstance();

        Profiler::stop("Kernel::__construct");

    }
Request: The Quantum Request class that is also injected into the Controllers.
Config: The detected configuration based on the subdomain and uri.
Internal Path Resolver: It contains all the internal paths.
Autoloader: Global autoloader.
Session: Session is instantiated automatically
Output: The template system is created and set up.
The Kernel
Kernel Middlewares
Before the kernel creates a hosted app its middlewares are executed:

The settings for the kernel level middlewares are located on: quantum/local/config/config.php


$QUANTUM_KERNEL_CONFIG = array(

    'allowed_ips' => array('50.193.88.145'),
    'blocked_ips' => array('::1', '50.193.88.145'),
    'allowed_countries' => array("US"),
    'blocked_countries' => array ("CN", "localhost"),
    'rate_limit' => '5',
    'rate_limit_time' => '3600',
    'session_rate_limit' => '3600',
    'session_rate_limit_time' => '3600',
    'hashids_salt' => 'def000000c228dd850bba03a98ced89c40b88bd807f1bbca7212e6feafb238fa74b811523e063bf1204adc1c8241b7ee3661ccdd69f3b98b696948434c3f2c0cef32322323'
);
Yo can comment out settings not used.

Current Middlewares:

Quantum\Middleware\PrettyErrors::class,
\Quantum\Middleware\ValidateAllowedIps::class,
\Quantum\Middleware\ValidateKernelRateLimit::class,
\Quantum\Middleware\MaintenanceMode::class,
\Quantum\Middleware\ValidatePostSize::class,
\Quantum\Middleware\ValidateCSRF::class,
\Quantum\Middleware\ValidateAppStatus::class,
\Quantum\Middleware\ValidateAppRateLimit::class,
\Quantum\Middleware\ValidateAllowedCountries::class
Pretty Errors:
It registers an error handler for the entire ecosystem. It uses Whoops for error messaging:

https://github.com/filp/whoops

Validate Allowed Ips:
it validates the allowed ips defined in quantum/config/config.php

Validate Kernel Rate Limit:
Validates the global kernel rate limit defined in quantum/config/config.php

Maintenance Mode:
It detects if the maintenance mode is enabled this is controlled through the teleport.

Validate Post Size
Handles post requests above allowed php configuration. Will throw a 500 error if needed.

Validate CSRF
CSRFs are validated automatically at this stage.

Validate App Status
We validate if the app is enabled

Validate App Rate Limit
Validates rate limit on the defined rate limit time.

Validate Allowed Countries
Allows to blocked or whitelisted countries

Custom Middlewares
You can also define custom middlewares that are executed after the regular kernel middlewares.

You can set them up at config.php like:

'middlewares' => [SomeMiddleware::class],
Critical Middlewares
You can define custom critical middlewares that are executed right after the kernel has been created.

Setup them at config.php like:

'critical_middlewares' => [FirewallMiddleware::class],
Please note that critical middlewares are executed before the database and application layers have been initialized, they are great for stuff like firewalls and other advanced request validation that do not require database or application access.

The Application Level
The Application Level
Quantum Hosted Apps
The Quantum Hosted Apps are compartmentalized applications that can be isolated or share components between them.

They should be the primary development method for all business logic.

Apps are located inside the quantum folder structure in the quantum/apps directory, this contains two folders: hosted and shared.

On the shared folder you can share components like controllers, models and views between apps.

On the hosted app individual apps are created.

The teleport command line contains a command for creating the app folder structure.

Once an app is created it has to be registered in the quantum/local/config/apps.php

$QUANTUM_HOSTED_APPS = array(

    array(

        'uri' => 'clubhub',
        'dir' => 'admin',
        'enabled' => true,
        'csrf_check_enabled' => '1',
        'http_request_methods' => 'GET',
        'rate_limit' => '2000',
        'rate_limit_time' => '3600'

    ),
    
    );
On the apps.php you define an app as an array that contains the following properties:

uri: The domain associated with the app.
dir: The folder associated with the app.
enabled: Disables or enables the app.
csrf_check_enabled: It enables Cross Site Request Forgery.
http_request_methods: the enabled request methods.
rate_limit: a global rate limit for this app.
rate_limit_time: Time associated with the rate limit.
 

The Application Level
Structure
This is the current folder structure for a hosted app.

ss.png

This folder structure can be generated by teleport like:

./teleport app name=myapp
 

The Application Level
Hosted App Architecture
The Basic App Structure is:

class AdminApp extends Quantum\HostedApp
{
    function __construct()
    {

    }

    public function init()
    {
        $this->runMiddlewares([ValidateAppAccess::class, ValidateAppRoutes::class, ValidateAppRoutesRateLimit::class, ValidateRouteAccessLevel::class]);
    }

    public function init_cli()
    {
        
    }

    public function setActiveController($controller)
    {
         parent::setActiveController($controller);
    }

    public function pre_controller_dispatch()
    {
        
    }

    public function post_controller_dispatch()
    {

    }

    public function pre_render()
    {

    }

    public function post_render()
    {

    }

    public function shutdown()
    {

    }
It should reside in the root folder of an app directory.

All of its methods will be called by the quantum.php bootstrap sequence in order.

Inherited methods from HostedApp:

 	setActiveController ($controller)
 
 	setActiveControllerProperty ($key, $value)
 
 	getEnvironmentConfig ()
 
 	getConfig ()
 
 	output ()
 
 	request ()
 
 	registerMiddlewares ($middlewares)
 
 	setTemplate ($template)
 
 	getMiddlewareProvider ()
 
 	executeMiddlewares ()
 
 	runMiddlewares ($middlewares)
 

The Application Level
Hosted App Configuration
All the app configuration files are located on the etc/config/ directory inside the app structure folder.

struct1.png

Inside the config directory we will find the following files:

config.php
This contains the app config

$QUANTUM_APP_CONFIG = array(

    'version' => '0.01',
    'name' => 'Admin',
    'developer' => 'CBC',
    'shared_secret' => 'tWGn0B7IiaultY3i',
    'admin_email' => 'support@nyrvsystems.com',
    "encryption_key" => 'def00000c4cb4a2ebcbde12d8e386e19f983eb648385302507e5c767e273291e5aba3af6a2dfdd65945f515ac2cfc62eb193c858ea500d5a4d1cecb907beb16316cd4009',
    "class_name" => "ProcurementApp",
    "default_template" => "admin"

);
cron.php
You define your application cron jobs here, they are run automatically once we enable the cron.php task.

This file is located on the quantum/script, you must set this cron job every minute.

Cron jobs won't overlap if you enable the allow_overlap.

They can be disabled if you set the enabled flag to 0

<?php

return array
(
    array(
        'expression' => '*/3 * * * *',
        'class' => 'CronController',
        'method' => 'import_magento_orders',
        'allow_overlap' => '0',
        'enabled' => '1'
    ),

    array(
        'expression' => '*/3 * * * *',
        'class' => 'CronController',
        'method' => 'import_cstore_orders',
        'allow_overlap' => '0',
        'enabled' => '1'
    ),

    array(
        'expression' => '*/1 * * * *',
        'class' => 'CronController',
        'method' => 'send_transactional_emails',
        'allow_overlap' => '0',
        'enabled' => '1'
    )

);
routes.php
All the routes are processed through the rules defined on the routes.php file please see the routes section.

$QUANTUM_APP_ROUTES = array
(
    array(

        'uri' => '/tests*',
        'controller' => 'tests',
        'method' => 'index',
        'min_access_level' => 'public',
        'rate_limit' => '1000',
        'rate_limit_time' => '3600',
        'csrf_check_enabled' => '1',
        'http_request_methods' => 'GET'
    ),);
modules.php
The modules.php file define the modules loaded by the App, this is according to the HMVC Modules Architecture.

<?php

return [
    
    'AppModule' => [
        'directory' => 'app_module'
    ]
    
];
This file will be merged with the global modules.php located in the quantum/etc/config directory to provide paths to the Autoloader to resolve classes.

The Application Level
Routes

A route defines a page in the Quantum Framework.

Routes automatically handle a page request, user authorization, rate limit, access control, and cross site request forgery.

The are defined inside app->etc->config->routes.php.

$QUANTUM_APP_ROUTES = array
(
    array(

        'uri' => '/blog/posts',
        'controller' => 'Blog',
        'method' => 'posts',
        'rate_limit' => '1000',
        'rate_limit_time' => '3600',
        'csrf_check_enabled' => '0',
        'http_request_methods' => 'GET',
        'allowed_countries' => array ("CN", "localhost"),
        'allowed_ips' => array('::1', '50.193.88.145'),
        'blocked_ips' => array('::1', '50.193.88.145'),
        'min_access_level' => 'registered',
        'max_access_level' => 'root',
        'strict_access_levels' => 'admin'
    ),
Parameters for a route:

uri: The URI fragment
controller: The ActiveController, you must omit the "Controller" for example for a BlogController you only need to define in the route "blog".
method: The called method inside the ActiveController
min_access_level: You can define a minimum access level.
strict_access_levels: a comma separated list of strict access levels.
rate_limit: Global rate limit for this route
rate_limit_time: Global rate limit for this route.
session_rate_limit: Rate limit for this session.
session_rate_limit_time: Rate limit for  a session.
csrf_check_enabled: Enable or disable the CSRF check all forms generated through Quantum\Form.
http_request_methods: Comma separated list of methods, currently not enforced, will be in the future.
The {id} Token
If your route requires a UUID to identify a resource you can define it in the route URI fragment like:

array(
     'uri' => '/organization/{id}',
     'controller' => 'organization',
     'method' => 'index',
     'min_access_level' => 'admin',
     'rate_limit' => '1000',
     'rate_limit_time' => '3600',
     'csrf_check_enabled' => '1',
     'http_request_methods' => "GET",
     'allowed_countries' => array ("CN", "localhost"),
     'allowed_ips' => array('::1', '50.193.88.145'),
     'blocked_ips' => array('::1', '50.193.88.145'),
     'min_access_level' => 'registered',
     'max_access_level' => 'public',
     'strict_access_levels' => 'admin'
),
This will:

Ensure the request has a numeric id or a UUID.
Ensure the position of the id
Allows to get the ID from the request class-$this->request->getId();
IDs can be either numeric or UUIDs.
The Wildcard Token
Wildcard token (*) can be added to an URI fragment like this:

array(

    'uri' => '/api*',
    'controller' => 'api',
    'method' => 'index',
    'min_access_level' => 'public',
    'rate_limit' => '1000',
    'rate_limit_time' => '3600',
    'csrf_check_enabled' => '0',
    'http_request_methods' => 'GET'
),
When a wildcard is detected the following events will occur:

It will use the second fragment of the UI as a method in the controller.
So in the above case for example /api/orders will call ApiController::orders.

Wildcard routes are only for prototyping and should never be use in production.

For Access Control see the article Route Access

Route Templates
Route Templates allow you to add multiple properties to your routes by pre defining them as templates. By using route templates you can considerably reduce the routes.php file size.

Route templates are located at:

/quantum/local/config/route_templates.php

A route template is a key based array where the key sets the template name, all the properties in the template will be added to the route valuetree.

Example template (route_templates.php):

'normal_rate' => [
    'session_rate_limit' => '5600',
    'session_rate_limit_time' => '3600',
    'rate_limit' => '3000',
    'rate_limit_time' => '3600'
],
You can apply a template to a route by defining them in the "templates" key of your routes declaration (routes.php).

array(
    'uri' => '/some/route/with_templates',
    'controller' => 'SomeController',
    'method' => 'some_method',
    'templates' => 'normal_rate|csrf_enabled|public_access|get_and_post|cache_enabled'
),
Multiple templates can be applied by concatenating them with the bar "|" separator.

You can define your own templates in the route_templates.php file.

Some of the current available templates are:

'normal_rate' => [
    'session_rate_limit' => '5600',
    'session_rate_limit_time' => '3600',
    'rate_limit' => '3000',
    'rate_limit_time' => '3600'
],

'csrf_disabled' => [
    'csrf_check_enabled' => '0'
],

'csrf_enabled' => [
    'csrf_check_enabled' => '1'
],

'admin_access' => [
    'min_access_level' => 'admin'
],

'public_access' => [
    'min_access_level' => 'public'
],

'registered_access' => [
    'min_access_level' => 'registered',
],

'get' => [
    'http_request_methods' => 'GET'
],

'post' => [
    'http_request_methods' => 'POST'
],

'get_and_post' => [
    'http_request_methods' => 'GET|POST'
],

'cache_enabled' => [
    'page_cache' => '1',
],

'cache_disabled' => [
    'page_cache' => '0',
],

'cache_everything' => [
    'page_cache_rule' => 'cache_everything'
],

'ignore_query_string' => [
    'page_cache_rule' => 'ignore_query_string'
],

'cache_logged_in_users' => [
    'page_cache_logged_in_users' => 1
],
All of the properties will be added in the exact order of your template declaration, this allows for flag overwriting if needed.

 

 

The Application Level
Middlewares
All Quantum Apps can run Quantum middlewares through different methods.

Direct Execution

The runMiddlewares App method takes an array of class names, and calls them in order from left to right.

public function init()
{
    $this->runMiddlewares([ValidateAppAccess::class, ValidateAppRoutes::class, ValidateAppRoutesRateLimit::class, ValidateRouteAccessLevel::class]);
}
Declare App Middlewares from your App Config: (config.php)
Quantum Kernel will automatically run the Middleware apps before your app is Created.

'middlewares' => [SetRouteCacheHeader::class, CorsHandler::class]
Declare Route Middlewares from your Route declaration: (routes.php)
Quantum Kernel will automatically run the Middleware apps after your App Middlewares

'middlewares' => [SetRouteCacheHeader::class, CorsHandler::class]
 

Your Middlewares must descend from 

Quantum\Middleware\Foundation\SystemMiddleware

They must be located in the App Middlewares or on the shared middlewares folder.

Some of the current middlewares ready to be used are for your apps are:

middlewares.png

The Application Level
Controllers
Controllers are where the business logic of all pages should be.

Controllers can be created by the Teleport CLI in the following manner:

./teleport -c name=blog app=admin

Where name is the name of the controller (The Controller part will be added automatically) and app is the app where it should be created.

Controllers are created and the appropriate method is called after an app is launched by the quantum.php bootstrap sequence.

The ControllersFactory injects all dependencies into them.

They reside in the controllers folder of hosted apps.

They contain methods that will be automatically called by the quantum api on each request.

From a controller you can set a variable to the output template system.

Basic structure:

<?

/*
 * class BlogController
 */

class BlogController extends Quantum\Controller
{
    
    /**
     * Create a controller, no dependency injection has happened.
    */
   function __construct()
   {

   }

    /**
     * Called after dependency injection, all environment variables are ready.
    */
   protected function __post_construct()
   {

   }

    /**
     * Called before calling the main controller action, all environment variables are ready.
    */
   protected function __pre_dispatch()
   {

   }

    /**
     * Called after calling the main controller action, all vars set by controller are ready.
    */
   protected function __post_dispatch()
   {

   }

   /**
     * Called after calling the main controller action, before calling Quantum\Output::render
    */
   protected function __pre_render()
   {

   }

   /**
     * Called after calling Quantum\Output::render
    */
   protected function __post_render()
   {

   }


   /**
     * Public: index
    */
    public function index()
    {
        $this->set('var', $var);
      
    }
    
    
}

?>
In the above controller a route would have to point to the Blog Controller and the index method.

Views are automatically rendered by the quantum bootstrap sequence, they should follow the convention inside the templates folder, so in this case you will need a blog/index.tpl view to render it.

Available Methods:

setTemplate ($template_name)
set ($var_name, $var_contents)
setIfNotEmpty ($var_name, $var_contents)
renderView ($view)
overrideMainView ($viewName, $shouldDisplayFullTemplate=true)
setPages ($pages)
setAutoRender ($shouldAutoRender)
setRenderFullTemplate ($shouldRender)
setGenericTableView ($page_title, $create_link=null)
setGenericFormView ($page_title)
getRegistryProperty ($key)
setRegistryProperty ($key, $value)
getRequestParam ($key, $fallback='')
hooks ()
getParentApp ()
callHooks ()
setPOSTHook ($classMethod, $required_params=array())
getCSRF ()

The Application Level
Request API Cascade
Quantum provides a number of methods that are called automatically on each request on both the HostedApp and the ActiveController.

The Standard Request Cascade:
HostedApp::__construct()
HostedApp::init()
ActiveController::__construct()
ActiveController::__post_construct()
HostedApp::setActiveController()
HostedApp::pre_controller_dispatch()
ActiveController::__pre_dispatch()
ActiveController::active_method()
ActiveController::__post_dispatch()
HostedApp::post_controller_dispatch()
HostedApp::pre_render()
ActiveController::__pre_render()
ActiveController::__post_render()
HostedApp::post_render()
HostedApp::shutdown()
You can opt-out of the methods you don't need by don't implement them.

These methods will be called in the order described above, in which the active_method() call will be the main Controller call defined in this route.

The Quantum API will automatically call these methods on each request, allowing you to execute code before and after you send a response to the client.

The Application Level
Models
Models in the Quantum Framework extend from Quantum\ActiverecordModel.

They are basically PHP Activerecord models where the class is an accessor of the table instance.

For more documentation about PHP ActiveRecord please visit: https://www.phpactiverecord.xyz/

You can teleport a model like:

./teleport -m name=Post app=admin

Basic Model Structure:

<?
class Post extends Quantum\ActiverecordModel { 

   static $table_name = 'posts';

   static $belongs_to = array(
      array('user', 'class_name' => 'User', 'foreign_key' => 'user_id')
    );
}

?>
Basic CRUD¶
Create
Read
Update
Delete
Massive
CRUD as defined by Wikipedia:

Create, read, update and delete (CRUD) are the four basic functions of persistent storage, a major part of nearly all computer software. Sometimes CRUD is expanded with the words retrieve instead of read or destroy instead of delete. It is also sometimes used to describe user interface conventions that facilitate viewing, searching, and changing information; often using computer-based forms and reports.

In other words, CRUD is the day-to-day tedium of saving and reading data. ActiveRecord removes the remedial and encumbering task of hand-writing SQL queries. Instead, you will only need to write the relevant parts to work with your data.

Create
This is where you save records to your database. Here we create a new post by instantiating a new object and then invoking the save() method.

 1 $post = new Post();
 2 $post->title = 'My first blog post!!';
 3 $post->author_id = 5;
 4 $post->save();
 5 # INSERT INTO `posts` (title,author_id) VALUES('My first blog post!!', 5)
 6 
 7 # the below methods accomplish the same thing
 8 
 9 $attributes = array('title' => 'My first blog post!!', 'author_id' => 5);
10 $post = new Post($attributes);
11 $post->save();
12 # same sql as above
13 
14 $post = Post::create($attributes);
15 # same sql as above
Read
These are your basic methods to find and retrieve records from your database. See the Finders section for more details.

 1 $post = Post::find(1);
 2 echo $post->title; # 'My first blog post!!'
 3 echo $post->author_id; # 5
 4 
 5 # also the same since it is the first record in the db
 6 $post = Post::first();
 7 
 8 # using dynamic finders
 9 $post = Post::find_by_name('The Decider');
10 $post = Post::find_by_name_and_id('The Bridge Builder',100);
11 $post = Post::find_by_name_or_id('The Bridge Builder',100);
12 
13 # using some conditions
14 $posts = Post::find('all',array('conditions' => array('name=?','The Bridge Builder')));
Update
To update you would just need to find a record first and then change one of its attributes. It keeps an array of attributes that are "dirty" (that have been modified) and so our sql will only update the fields modified.

1 $post = Post::find(1);
2 echo $post->title; # 'My first blog post!!'
3 $post->title = 'Some real title';
4 $post->save();
5 # UPDATE `posts` SET title='Some real title' WHERE id=1
6 
7 $post->update_attributes(array('title' => 'Some other title', 'author_id' => 1));
8 # UPDATE `posts` SET title='Some other title', author_id=1 WHERE id=1
Delete
Deleting a record will not destroy the object. This means that it will call sql to delete the record in your database, however, you can still use the object.

1 $post = Post::find(1);
2 $post->delete();
3 # DELETE FROM `posts` WHERE id=1
4 
5 echo $post->title; # Some other title
Massive Update or Delete
You can do a massive update or massive delete easily. Look at this example:

 1 # MASSIVE UPDATE
 2 # Model::table()->update(AttributesToUpdate, WhereToUpdate);
 3 Post::table()->update(array('title' => 'Massive title!', /* Other attributes... */, array('id' => array(1, 3, 7));
 4 # UPDATE `posts` SET title = `Massive title!` WHERE id IN (1, 3, 7)
 5 
 6 # MASSIVE DELETE
 7 # Model::table()->delete(WhereToDelete);
 8 Post::table()->delete(array('id' => array(5, 9, 26, 30));
 9 # DELETE FROM `posts` WHERE id IN (5, 9, 26, 30)
Associations¶
Common options
has_many
has_many through
belongs_to
has_one
Self-referential
What are associations? By declaring associations on your models, you allow them to communicate with each other. These associations should match the way data in your tables relate to each other.

Common options
These are available amongst each type of association.

conditions: string/array of finder conditions
readonly: whether associated objects can be saved/destroyed
select: specify fields in the select clause
class_name: the class name of the associated model
foreign_key: name of foreign_key

Let's take a look at these options with a few different association types

conditions
Below, we specify that associated payments of an order object should not be void.

1 class Order extends ActiveRecord\Model {
2   static $has_many = array(
3     array('payments', 'conditions' => array('void = ?' => array(0)))
4   );
5 }
readonly
If you add a readonly option to your association, then the associatied object cannot be saved, although, the base object can still be saved.

 1 class Payment extends ActiveRecord\Model {
 2   static $belongs_to = array(
 3     array('user', 'readonly' => true)
 4   );
 5 }
 6 
 7 $payment = Payment::first();
 8 $payment->paid = 1;
 9 $payment->save(); # this will save just fine
10 
11 $payment->user->first_name = 'John';
12 $payment->user->save(); # this will throw a ReadOnlyException
select
Sometimes you may not need all of the fields back from one of your associations (e.g. it may be a ridiculously large table) and so you can specify the particular fields you want.

1 class Payment extends ActiveRecord\Model {
2   static $belongs_to = array(
3     array('person', 'select' => 'id, first_name, last_name')
4   );
5 }
class_name
In this example payment has a one-to-one relationship with a user, but we want to access the association thru "person." Thus, we have to provide the class name of the associated model; otherwise, ActiveRecord would try to look for a "Person" class.

1 class Payment extends ActiveRecord\Model {
2   static $belongs_to = array(
3     array('person', 'class_name' => 'User')
4   );
5 }
has_many
A one-to-many relationship. You should use a pluralized form of the associated model when declaring a has_many association, unless you want to use the class_name option.

 1 # one-to-many association with the model "Payment" 
 2 class User extends ActiveRecord\Model {
 3   static $has_many = array(
 4     array('payments')
 5   );
 6 }
 7 
 8 $user = User::first();
 9 print_r($user->payments); # => will print an array of Payment objects
10 
11 $payment = $user->create_payment(array('amount' => 1)); # build|create for associations.


Options (not part of common options)

limit/offset: limit the number of records
primary_key: name of the primary_key of the association (assumed to be "id")
group: GROUP BY clause
order: ORDER BY clause
through: the association used to go "through"

1 class Order extends ActiveRecord\Model {
2   static $has_many = array(
3     array('payments', 'limit' => 5),
4     array('items', 'order' => 'name asc', 'group' => 'type')
5   );
6 }
has_many through (many to many)
This is a convenient way to configure a many-to-many association. In this example an order is associated with users by going the its payments association.

 1 class Order extends ActiveRecord\Model {
 2   static $has_many = array(
 3     array('payments'),
 4     array('users', 'through' => 'payments')
 5   );
 6 }
 7 
 8 class Payment extends ActiveRecord\Model {
 9   static $belongs_to = array(
10     array('user'),
11     array('order')
12   );
13 }
14 
15 class User extends ActiveRecord\Model {
16   static $has_many = array(
17     array('payments')
18   );
19 }
20 
21 $order = Order::first();
22 # direct access to users
23 print_r($order->users); # will print an array of User object


belongs_to
This indicates a one-to-one relationship. Its difference from has_one is that the foreign key will be on the table which declares a belongs_to association. You should use a singular form of the associated model when declaring this association, unless you want to use the class_name option.

1 class Payment extends ActiveRecord\Model {
2   static $belongs_to = array(
3     array('user')
4   );
5 }
6 
7 $payment = Payment::first();
8 echo $payment->user->first_name; # first_name of associated User object


Options (not part of common options)

primary_key: name of the primary_key of the association (assumed to be "id")

has_one
This indicates a one-to-one relationship. A has_one will have the foreign key on the associated table unlike belongs_to. You should use a singular form of the associated model when declaring this association, unless you want to use the class_name option.

1 class Payment extends ActiveRecord\Model {
2   static $has_one = array(
3     array('receipt')
4   );
5 }


Options (not part of common options)

primary_key: name of the primary_key of the association (assumed to be "id")
through: the association used to go "through"

has_one through
A one-to-one association. In this example, an owner has a quarter_back by going through its team association.

 1 class Owner extends ActiveRecord\Model {
 2   static $has_one = array(
 3     array('team'),
 4     array('quarter_back', 'through' => 'team')
 5   );
 6 }
 7 
 8 class Team extends ActiveRecord\Model {
 9   static $belongs_to = array(
10     array('owner')
11   );
12 
13   static $has_one = array(
14     array('quarter_back')
15   );
16 }
17 
18 class QuarterBack extends ActiveRecord\Model {
19   static $belongs_to = array(
20     array('team')
21   );
22 }


Self-referential
Model's can declare associations to themselves. This can be helpful for table auditing, or in the example below, where a post would need to know about its parent.

1 class Post extends ActiveRecord\Model {
2   static $belongs_to = array(array('parent_post', 'class_name' => 'Post'));
3 }
Callbacks¶
Before callbacks
After callbacks
Callbacks allow the programmer to hook into the life cycle of an ActiveRecord\Model object. You can control the state of your object by declaring certain methods to be called before or after methods are invoked on your object inside of ActiveRecord.

Before callbacks
If a before_* callback returns false, execution of any other callbacks after the offending callback will not be fired and the model will not be saved/deleted.

before_save: called before a model is saved
before_create: called before a NEW model is to be inserted into the database
before_update: called before an existing model has been saved
before_validation: called before running validators
before_validation_on_create: called before validation on a NEW model being inserted
before_validation_on_update: same as above except for an existing model being saved
before_destroy: called before a model has been deleted

 1 class Order extends ActiveRecord\Model {
 2   static $before_create = array('apply_tax'); # new records only
 3   static $before_save = array('upcase_state'); # new OR updated records
 4 
 5   public function apply_tax() {
 6     if ($this->state == 'VA')
 7       $tax = 0.045;
 8     elseif ($this->state == 'CA')
 9       $tax = 0.10;
10     else
11       $tax = 0.02;
12 
13     $this->tax = $this->price * $tax;
14   }
15 
16   public function upcase_state() {
17     $this->state = strtoupper($this->state);
18   }
19 }
20 
21 $attributes = array('item_name' => 'Honda Civic',
22   'price' => 7000.00, 'state' => 'va');
23 
24 $order = Order::create($attributes);
25 echo $order->tax; # => 315.00
26 echo $order->state; # => VA
27 
28 # somehow our order changed states!
29 $order->state = 'nc';
30 $order->save();
31 echo $order->state; # => NC
After callbacks
after_save: called after a model is saved
after_create: called after a NEW model has been inserted into the database
after_update: called after an existing model has been saved
after_validation: called after running validators
after_validation_on_create: called after validation on a NEW model being inserted
after_validation_on_update: same as above except for an existing model being saved
after_destroy: called after a model has been deleted

 1 class User extends ActiveRecord\Model {
 2   static $after_create = array('send_new_user_email'); # new records only
 3   static $after_destroy = array('delete_all_related_data');
 4 
 5   public function delete_all_related_data() {
 6     # delete all associated objects
 7   }
 8 
 9   public function send_new_user_email() {
10     mail($this->email, "Thanks for signing up, {$this->name}!", "The subject");
11   }
12 }
13 
14 $attributes = array('name' => 'Jax', 'email' => 'nonya@nonya.com');
15 $user = User::create($attributes);
16 # an e-mail was just sent...
17 
18 $user->delete();
19 # everything associated with this user was just deleted
Because we have embraced a convention over configuration philosophy, using our library is not painful. The conventions are easy to remember which will also contribute to stream-lining your productivity as a developer.

If you've already seen the Configuration / Setup guide, then you know that there isn't much to it. Therefore, using PHP ActiveRecord mainly requires you to acquaint yourself with some simple conventions. Once you've done that, you can move on to the more advanced features.

ActiveRecord assumes the following conventions:

1 # name of your class represents the singular form of your table name.
2 class Book extends ActiveRecord\Model {}
3 
4 # your table name would be "people" 
5 class Person extends ActiveRecord\Model {}
The primary key of your table is named "id".

1 class Book extends ActiveRecord\Model {}
2 
3 # SELECT * FROM `books` where id = 1
4 Book::find(1);
Overriding conventions
Even through ActiveRecord prefers to make assumptions about your table and primary key names, you can override them. Here is a simple example showing how one could configure a specific model.

 1 class Book extends ActiveRecord\Model
 2 {
 3   # explicit table name since our table is not "books" 
 4   static $table_name = 'my_book';
 5 
 6   # explicit pk since our pk is not "id" 
 7   static $primary_key = 'book_id';
 8 
 9   # explicit connection name since we always want our test db with this model
10   static $connection = 'test';
11 
12   # explicit database name will generate sql like so => my_db.my_book
13   static $db = 'my_db';
14 }
Utilities¶
Delegators
Attribute Setters
Attribute Getters
Aliased attributes
Protected attributes
Accessible attributes
Serialization
Automatic Timestamps
ActiveRecord offers numerous ways to make your life easier by adding some interesting features to your models.

Delegators
This is similar to attribute aliasing, except that it works via your associations. You can alias an attribute on your model to use a particular attribute on an association. Let's take a look.

 1 class Person extends ActiveRecord\Model {
 2   static $belongs_to = array(array('venue'),array('host'));
 3   static $delegate = array(
 4     array('name', 'state', 'to' => 'venue'),
 5     array('name', 'to' => 'host', 'prefix' => 'host'));
 6 }
 7 
 8 $person = Person::first();
 9 $person->state     # same as calling $person->venue->state
10 $person->name      # same as calling $person->venue->name
11 $person->host_name # same as calling $person->host->name
Attribute setters
Setters allow you to define custom methods for assigning a value to one of your attributes. This means you can intercept the assign process and filter/modify the data to your needs. This is helpful in a situation such as encrypting user passwords. Normally, you define a setter which does not carry the same name as your attribute, but you can set your attribute inside of the method. In the example below, $user->password is a virtual attribute: if you try to read/access the attribute instead of assign, an UndefinedPropertyException will be thrown.

 1 class User extends ActiveRecord\Model {
 2 
 3   # A setter method must have set_ prepended to its name to qualify.
 4   # $this->encrypted_password is the actual attribute for this model.
 5   public function set_password($plaintext) {
 6     $this->encrypted_password = md5($plaintext);
 7   }
 8 }
 9 
10 $user = new User;
11 $user->password = 'plaintext';  # will call $user->set_password('plaintext')
12 # if you did an echo $user->password you would get an UndefinedPropertyException
If you define a custom setter with the same name as an attribute then you will need to use assign_attribute() to assign the value to the attribute. This is necessary due to the way Model::__set() works. For example, assume 'name' is a field on the table and we're defining a custom setter called 'name':

 1 class User extends ActiveRecord\Model {
 2 
 3   # INCORRECT:
 4   # function set_name($name) {
 5   #   $this->name = strtoupper($name);
 6   # }
 7 
 8   public function set_name($name) {
 9     $this->assign_attribute('name',strtoupper($name));
10   }
11 }
12 
13 $user = new User;
14 $user->name = 'bob';
15 echo $user->name; # => BOB
Attribute getters
Getters allow you to intercept attribute/property value retrieval on your models. They are defined in a similar manner to setters. See Model::__get for details.

Aliased attributes
This option is fairly straight-forward. An aliased attribute allows you to set/get the attribute via a different name. This comes in handy when you have terrible field names like field_one, field_two, or for legacy tables. In this example, the alias first_name is created to reference the existing field person_first_name.

 1 class Person extends ActiveRecord\Model {
 2   static $alias_attribute = array(
 3     'first_name' => 'person_first_name',
 4     'last_name' => 'person_last_name');
 5 }
 6 
 7 $person = Person::first();
 8 echo $person->person_first_name; # => Jax
 9 
10 $person->first_name = 'Tito';
11 echo $person->first_name; # => Tito
12 echo $person->person_first_name; # => Tito
Protected attributes
Blacklist of attributes that cannot be mass-assigned. Protecting these attributes allows you to avoid security problems where a malicious user may try to create additional post values. This is the opposite of accessible attributes.

 1 class User extends ActiveRecord\Model {
 2   static $attr_protected = array('admin');
 3 }
 4 
 5 $attributes = array('first_name' => 'Tito','admin' => 1);
 6 $user = new User($attributes);
 7 
 8 echo $user->first_name; # => Tito
 9 echo $user->admin; # => null
10 # now no one can fake post values and make themselves an admin against your will!
Accessible attributes
Whitelist of attributes that are checked from mass-assignment calls such as constructing a model or using Model::update_attributes(). This is the opposite of protected attributes. Accessible attributes can also be used as a security measure against fake post values, except that it is often more pragmatic because it is a whitelist approach.

 1 class User extends ActiveRecord\Model {
 2   static $attr_accessible = array('first_name');
 3 }
 4 
 5 $attributes = array('first_name' => 'Tito','last_name' => 'J.','admin' => 1);
 6 $user = new User($attributes);
 7 
 8 echo $person->last_name; # => null
 9 echo $person->admin; # => null
10 echo $person->first_name; # => Tito
11 # first_name is the only attribute that can be mass-assigned, so the other 2 are null
Serialization
This is not the normal kind of PHP serialization you are used to. This will not serialize your entire object; however, it will serialize the attributes of your model to either an xml or a json representation. An options array can take the following parameters:

only: a string or array of attributes to be included.
except: a string or array of attributes to be excluded.
methods: a string or array of methods to invoke. The method's name will be used as a key for the final attributes array along with the method's returned value
include: a string or array of associated models to include in the final serialized product.
skip_instruct: set to true to skip the declaration.

Below only includes Model::to_json() examples; however, you can use all of the examples with Model::to_xml()

 1 class User extends ActiveRecord\Model {
 2   static $has_many = array(array('orders'));
 3 
 4   public function name() {
 5     return $this->first_name .' '. $this->last_name;
 6   }
 7 }
 8 
 9 # assume these fields are on our `users` table:
10 # id, first_name, last_name, email, social_security, phone_number
11 
12 $user = User::first();
13 
14 # json should only contain id and email
15 $json = $user->to_json(array(
16   'only' => array('id', 'email')
17 ));
18 
19 echo $json; # => {"id":1,"email":"none@email.com"}
20 
21 # limit via exclusion (here we use a string, but an array can be passed)
22 $json = $user->to_json(array(
23   'except' => 'social_security'
24 ));
25 
26 echo $json; # => {"id":1,"first_name":"George","last_name":"Bush",
27             #     "email":"none@email.com","phone_number":"555-5555"}
28 
29 # call $user->name() and the returned value will be in our json
30 $json = $user->to_json(array(
31   'only' => array('email', 'name'),
32   'methods' => 'name'
33 ));
34 
35 echo $json; # => {"name":"George Bush","email":"none@email.com"}
36 
37 # include the orders association
38 $json = $user->to_json(array(
39   'include' => array('orders')
40 ));
41 
42 # you can nest includes .. here orders also has a payments association
43 $json = $user->to_json(array(
44   'include' => array('orders' => array('except' => 'id', 'include' => 'payments')
45 ));
DateTime fields are serialized to ISO8601 format by default. This format can be changed by setting ActiveRecord\Serialization::$DATETIME_FORMAT. You can use a raw formatter or any of the pre-defined formats defined in DateTime::$FORMAT

1 ActiveRecord\Serialization::$DATETIME_FORMAT = 'Y-m-d';
2 ActiveRecord\Serialization::$DATETIME_FORMAT = 'atom';
3 ActiveRecord\Serialization::$DATETIME_FORMAT = 'long';
4 ActiveRecord\Serialization::$DATETIME_FORMAT = \DateTime::RSS;
Automatic Timestamps
Models with fields named created_at and updated_at will have those fields automatically updated upon model creation and model updates.

Automatic UUIDs (V4)
Models with a field named uuid will receive a new V4 UUID upon model creation.

 

 

 

The Application Level
CRUD Interfaces
Quantum provides a convenient way for CRUD into models.

The CrudInterfaces work by attaching themselves to the request object and are triggered automatically on a POST request.

They are intended to be coupled with the Validator and Form classes for agility.

Create Interface
if ($catalog = CrudInterface::create("POMW_GatewayClient", [
    'account_id' => $this->user->getAccountId(),
    'uri' => Quantum\QString::random(16),
    'credentials_password' => \Quantum\PasswordStorage::create_hash($this->request->getParam('password'))]))
{
    $this->request->redirect('/settings/gateway_clients');
}
Basic Implementation:

CrudInterface::create('ModelName');
It will return a constructed model on success.

The service contract for the CrudInterface::create method is:

public static function create($modelName, array $additionalParams = array(), array $requiredParams = array(), $closure = null).

Where $modelName will be a string with the Model name, the $additionalParams is a key-value array that should be injected into this model, the $requiredParams is an array of parameters that have to be non empty in order for the interface to be activated, the $closure callback provides a method for execution of code after a successful operation.

The create interface will return a newly created object on success or false.

Validator, Form, and CrudInterface examples:

$validator = new Quantum\RequestParamValidator();
$validator->rules([
    'name' => 'required|string',
    'lastname' => 'required|string'
]);

if ($validator->validatePost())
{
    if ($catalog = CrudInterface::create("User", [
        'account_id' => $this->user->getAccountId(),
        'api_key' => Quantum\QString::random(16),
        'password' => Quantum\PasswordStorage::create_hash($this->request->getParam('password'))]))
    {
	    //callback after create
        $this->request->redirect('/settings/gateway_clients');
    }
}

$this->setIfNotEmpty('error', $validator->getErrorsHtml());

$form = qform (new AdminFormElementsFactory());
$form->text('Name', 'name');
$form->text('Last Name', 'lastname');
$form->text('Email', 'email');
$form->setAllFieldsAsRequired()->setNonRequiredParam('lastname');
$form->toOutput();
In the previous example, we assume we are inside a controller handler method, in it we create a validator, a CRUD interface and a form with name, last name, and email, which has all fields as required except for last name.

Once this form is submitted we validate the POST request parameters with the previously initiated validator, if this passes all validations correctly (validatePost call) the CrudInterface is executed which automatically handles the Request petition by binding into the incoming parameters and mapping them to the model database layer.

Please see the API reference for the service contract for this incoming interface.

Delete Interface
The DeleteInterface provides a convenient way to delete an object.

Basic Implementation:

CrudInterface::delete('POMW_Catalog', ['delete_pomw_catalog', 'pomw_catalog_id']);
Deleting a record will not destroy the object. This means that it will call SQL to delete the record in your database, however, you can still use the object which will be returned by the static delete method.

The service contract for the delete CRUD interface.

public static function delete($modelName, array $requiredParams = array(), $closure = null)
$modelName, is the name of the Class or an instance of an object.
$requiredParams, is an array of parameters that have to be non empty in order for the interface to be activated,
$closure callback provides a method for execution of code after a successful operation.
The $modelName can be both a string or an object.

If $modelName is a string, the DeleteInterface will listen for a parameter named exactly like "$modelName_id" which must contain a numeric ID or a UUID, which will be used to do a $modelname::find_by_id() call.

if it is instead an instance of ActiverecordModel, the method will not require it. In order to actually call the delete method of the located object the interface will look for 2 methods: first for the destroy() method, if that one is not found it will try to call the native Activerecord delete() method, in this case by using the destroy() method you can execute additional logic to validate or delete children items.

The DeleteInterface will try to locate an active user from Auth::getUserSession(), if it is found it will do the following things: It will create a UserActivity object entry which will log the acting user_id and also the type of object deleted serialized in JSON format.

The CRUD interface will also create a DeletedObject, which will contain the $modelName, the original object Data serialized in JSON format, if a $actingUser was located it will store both his account id and his DB id.

Please note that the DeleteInterface does not do any validation about object ownership, that must be handled by either a validator or by additional logic in a controller or model, in which probably the destroy method can be used, or the native AR closures.

Edit Interface:
The Edit provides a convenient way to edit an object.

Basic Implementation:

CrudInterface::edit($object)
It will return the edited object or null if the method is not POST.

Service Contract:

public static function edit(ActiveRecord\Model $model, array $additionalParams = array(), array $requiredParams = array(), $closure = null)
Parameters:

$model = A valid ActiveRecord non null instance.
$additionalParams = An Array of additional Parameters that will be added to the stashed parameters.
$requiredParams = Required params in order for the request to execute.
Other Implementation:

$edited_work = CrudInterface::edit($current_work,
    array(
    "check_out" => datestamp(),
    "completed" => 1
    ), 
    array('account_id'));
Example with Validation and Form:

public function edit_workgroup()
{
    $workgroup = WorkGroup::find_by_uuid($this->request->getId());

    if (empty($workgroup))
        $this->output->display404();

    $validator = new Quantum\RequestParamValidator();
    $validator->rules([
        'name' => 'required|string',
        'uri' => 'required|string|unique_but_ignore:WorkGroup,'.$workgroup->id,
        'code' => 'required|string|unique_but_ignore:WorkGroup,'.$workgroup->id
    ]);

    if ($validator->validatePost())
    {
        if (CrudInterface::edit($workgroup))
            $this->set('success', "Workgroup saved!");
    }

    $this->setIfNotEmpty('error', $validator->getErrorsHtml());

    $form = qform (new AdminFormElementsFactory());
    $form->text('Name', 'name', $workgroup->name);
    $form->text('Uri', 'uri', $workgroup->uri);
    $form->text('Code','code', $workgroup->code);
    $form->submitButton("Edit Work Group")->setAllFieldsAsRequired()->toOutput();

    $this->set('active_menu', 'settings/workgroups');
    $this->setGenericFormView('Edit Work Group: '.$workgroup->name);
}
 

 

 

The Application Level
Templates
Templates handle the visual design part of a Quantum Application.

They are coded in html with php logic handled by the Smarty templating language.

Templates are a collection of a layout (header and footer) and views for public controller routes.

Basic Structure
The Basic Folder Structure of a Quantum template is:

templatestructure.png

Errors Folder:

404.tpl A file that will be rendered by the Quantum\Output::display404.
500.tpl A file that will be rendered by the Quantum\Output::displayAppError('500').
Generic Directory:

form.tpl File that will be compiled by Quantum\Output::setGenericFormView;
table.tpl File that will be compiled by Quantum\Output::setGenericTableView;
Layout Directory:

header.tpl The header of the template.
footer.tpl The footer of the template.
Views Directory:
The Views directory follows the convention $controllerName/$method.tpl. Directories and views inside will be rendered automatically.

Overriding Views:
You can override the mainView in any controller by calling the Quantum\Output::overrideMainView method.

Overriding automatical view from a controller example:

$this->output->overrideMainView('developer/view_gateway_client_creds.tpl');
Setting a template:
You can set a template from a controller method:

public function index()
{
	$this->setTemplate('admin');
}
Or From an App pre controller dispatch method:

public function pre_controller_dispatch()
{
    $this->setTemplate('admin');
}
Or by directly calling it from the Output Singleton:

QM::output()->setTemplate('template_name');
Views are explained in the following article.

 

 

 

 

The Application Level
Views
Views are contained inside templates.

Quantum uses the Smarty templating engine for rendering views and templates.

The Smarty documentation can be found at:

https://www.smarty.net/docs/en/

Variables
Any variable set to the Quantum\Output class will be available from the rendered templates.

You can set variables from the controller like:

public function index()
{
	$this->set('name', 'John');}
}

Then you can display the name variable inside a tpl file like:

{$name}
AutoRendering
Quantum automatically renders views if a route resolves correctly and it's mapped to a controller method.

It uses the following convention inside a template views folder: $controllerName/method.

So let's say we define the following route:

array(

    'uri' => '/orders',
    'controller' => 'Orders',
    'method' => 'index',
    'session_rate_limit' => '5600',
    'session_rate_limit_time' => '3600',
    'rate_limit' => '3000',
    'rate_limit_time' => '3600',
    'csrf_check_enabled' => '1',
    'http_request_methods' => 'GET',
    'min_access_level' => 'public',
),
This route will require a controller named Orders and will call its method named index.

public function index()
{

}
This will AutoRender a view in the defined template, with the convention:

template > views > orders > index.tpl.
If the template contains a layout folder, the AutoRender sequence will fetch and compile in the following order:

Header > AutoView > Footer.
Disabling AutoRender.
You can disable the AutoRender completely by calling from a controller:

public function index()
{
    $this->setAutoRender(false);
}
 
 
 

The Application Level
The Templating Engine
Quantum uses the Smarty Template Engine.

Preface xiii

Getting Started 1
What is Smarty? 3
Installation 5
Requirements 5

Basic Installation 5

Extended Setup 9

Smarty  For Template Designers 12
Basic Syntax 16
Comments 16

Variables 18

Functions 20

Attributes 20

Embedding Vars in Double Quotes 21

Math 22

Escaping Smarty Parsing 23

Variables 26
Variables  assigned from PHP 26

Associative arrays 27

Array indexes 28

Objects 29

Variable scopes 30

Variables loaded from config files 31

{$smarty} reserved variable 33

Request variables 33

{$smarty.now} 34

{$smarty.const} 34

{$smarty.capture} 34

{$smarty.config} 35

{$smarty.section} 35

{$smarty.template} 35

{$smarty.current_dir} 35

{$smarty.version} 35

{$smarty.block.child} 35

{$smarty.block.parent} 35

{$smarty.ldelim}, {$smarty.rdelim} 35

Variable Modifiers 36
capitalize 37

cat 38

count_characters 39

count_paragraphs 40

count_sentences 41

count_words 42

date_format 43

default 46

escape 47

indent 49

lower 51

nl2br 51

regex_replace 52

replace 53

spacify 54

string_format 55

strip 56

strip_tags 57

truncate 58

upper 60

wordwrap 61

Combining Modifiers 64
Built-in Functions 65
{$var=...} 65

{append} 67

{assign} 68

{block} 71

{call} 76

{capture} 78

{config_load} 80

{debug} 83

{extends} 83

{for} 84

{foreach},{foreachelse} 86

@index 90

@iteration 91

@first 92

@last 93

@show 93

@total 94

{function} 94

{if},{elseif},{else} 96

{include} 98

{include_php} 102

{insert} 103

{ldelim},{rdelim} 105

{literal} 107

{nocache} 107

{php} 108

{section},{sectionelse} 109

.index 116

.index_prev 117

.index_next 117

.iteration 118

.first 120

.last 120

.rownum 120

.loop 120

.show 121

.total 122

{strip} 122

{while} 123

Custom Functions 125
{counter} 125

{cycle} 126

{eval} 127

{fetch} 129

{html_checkboxes} 130

{html_image} 133

{html_options} 134

{html_radios} 138

{html_select_date} 141

{html_select_time} 145

{html_table} 148

{mailto} 151

{math} 152

{textformat} 155

Config Files 158
Debugging Console 160
Smarty For Programmers 161
Constants 165
SMARTY_DIR 165

Smarty Class Variables 166
$template_dir 166

$compile_dir 166

$config_dir 166

$plugins_dir 167

$debugging 167

$debug_tpl 168

$debugging_ctrl 168

$auto_literal 168

$autoload_filters 168

$compile_check 169

$force_compile 169

$caching 169

$cache_id 170

$cache_dir 170

$cache_lifetime 170

$cache_handler_func 170

$cache_modified_check 171

$config_overwrite 171

$config_booleanize 171

$config_read_hidden 172

$config_fix_newlines 172

$default_template_handler_func 172

$php_handling 172

$trusted_dir 172

$left_delimiter 172

$right_delimiter 172

$compiler_class 173

$request_vars_order 173

$request_use_auto_globals 173

$compile_id 173

$use_sub_dirs 174

$default_modifiers 174

$default_resource_type 174

Smarty Class Methods() 175
append() 176

appendByRef() 177

assign() 178

assignByRef() 180

clearAllAssign() 181

clearAllCache() 182

clearAssign() 183

clearCache() 184

clearCompiledTemplate() 185

clearConfig() 186

compileAllConfig() 187

compileAllTemplates() 188

configLoad() 189

createData() 190

createTemplate() 191

disableSecurity() 193

display() 194

enableSecurity() 196

fetch() 197

getConfigVars() 199

getRegisteredObject() 200

getTags() 201

getTemplateVars() 202

isCached() 203

loadFilter() 205

registerFilter() 206

registerPlugin() 207

registerObject() 210

registerResource() 211

templateExists() 212

unregisterFilter() 213

unregisterPlugin 214

unregisterObject() 215

unregisterResource() 216

testInstall() 217

Caching 218
Setting Up Caching 218

Multiple  Caches Per Page 220

Cache Groups 222

Controlling Cacheability of Plugins' Output 223

Advanced Features 226
Security 226

Changing  settings by template 228

Template Inheritance 229

Streams 231

Objects 232

Static Classes 233

Prefilters 234

Postfilters 235

Output Filters 235

Cache Handler Function 236

Resources 238

Templates from $template_dir 238

Templates  from any directory 238

Templates from strings 239

Template inheritance defined by PHP script 240

Templates  from other sources 240

Default template handler function 243

Extending  Smarty With Plugins 244
How Plugins Work 244

Naming Conventions 244

Writing Plugins 245

Template Functions 245

Modifiers 247

Block Functions 249

Compiler Functions 251

Prefilters/Postfilters 252

Output Filters 253

Resources 254

Inserts 256

Appendixes 258
Troubleshooting 260
Smarty/PHP errors 260

Tips & Tricks 262
Blank Variable Handling 262

Default Variable Handling 262

Passing variable title to header template 263

Dates 264

WAP/WML 265

Componentized Templates 267

Obfuscating E-mail Addresses 268

Resources 269
BUGS 270
 

 

List of Examples

Required  Smarty library files 5
Set SMARTY_DIR constant manually 6
Supply absolute path to library file 6
Add the library path to the php.ini file 6
Appending the include path in a php script with ini_set() 7
What the file structure looks like 7
Permissions and making directories writable 8
/web/www.example.com/guestbook/templates/index.tpl 8
Editing /web/www.example.com/docs/guestbook/index.php 9
/php/includes/guestbook/setup.php 10
/web/www.example.com/guestbook/htdocs/index.php 11
Comments  within a template 17
Variables 19
function syntax 20
function attribute syntax 21
Syntax examples 22
Examples 22
math examples 23
Using  the auto-literal feature 24
changing delimiters example 25
Example variables 26
Assigned variables 27
Accessing associative array variables 28
Accessing  arrays by index 29
Accessing object properties 30
Variable scope examples 31
config variables 32
Displaying request variables 33
Modifier examples 36
capitalize 38
cat 39
count_characters 40
count_paragraphs 41
count_sentences 42
count_words 43
date_format 44
default 47
escape 48
Other examples 49
indent 50
lower 51
nl2br 52
regex_replace 53
replace 54
spacify 55
string_format 56
strip 57
strip_tags 58
truncate 60
upper 61
wordwrap 62
6.1. combining modifiers 64

Simple assignment 65
Assignment with math 66
Assignment of an array element 66
Assignment of an multidimensional array element 66
Appending an array 66
Assigment in the scope of calling template 67
{append} 68
{assign} 69
{assign} as a nocache variable 69
{assign}  with some maths 69
{assign} in the scope of calling template 70
{assign} a variable to current scope tree 70
{assign}  a global variable 70
Accessing {assign} variables from a PHP script 71
Simple {block} example 72
Prepend {block} example 73
Append {block} example 74
{$smarty.block.child} example 75
{$smarty.block.parent} example 76
Calling a recursive menu example 78
{capture} with the name attribute 79
{capture} into a template variable 80
{capture} into a template array variable 80
{config_load} 82
function {config_load} with section 83
Simple {extends} example 84
A  simple {for} loop 85
Using  the max attribute 85
Excution of {forelse} 86
A  simple {foreach} loop 87
Demonstrates the an additional variable 88
{foreach} with nested and 89
Database example with {foreachelse} 90
example 91
example:  is div by 91
example: is even/odd by 92
property example 93
property example 93
property example 94
property example 94
Recursive menu {function} example 95
{if} statements 97
{if}  with more examples 98
Simple {include} example 99
{include} passing variables 100
{include}  using parent scope 100
{include}  with disabled caching 101
{include} with individual cache lifetime 101
{include}  with forced caching 101
{include} and assign to variable 101
Various {include} resource examples 102
function {include_php} 103
function {insert} 104
{ldelim}, {rdelim} 106
Another Javascript example 106
{literal} tags 107
Preventing a template section from  being cached 108
php code within {php} tags 108
{php} tags with global and assigning a variable 108
Looping a simple array with {section} 111
{section} without an assigned array 112
Naming a {section} 112
Looping an associative array with {section} 113
{section} demonstrating the loop variable 114
Nested {section}'s 115
Database example with a {sectionelse} 116
{section} index property 117
index, index_next and index_prev properties 118
A section's iteration property 119
{section} property first and last 120
{section} property loop 121
show property 122
total property example 122
{strip} tags 123
{while} loop 124
8.1. {counter} 126

8.2. {cycle} 127

8.3. {eval} 128

Another {eval} example 129
{fetch} examples 130
{html_checkboxes} 132
Database example (eg PEAR or ADODB): 133
{html_image} example 134
Associative array with the options attribute 135
Dropdown with seperate arrays for values and ouptut 136
Database example (eg ADODB or PEAR) 137
Dropdown's with <optgroup> 138
{html_radios} first example 139
{html_radios} second example 140
{html_radios} - Database example (eg PEAR or ADODB): 141
{html_select_date} 144
{html_select_date} second example 145
{html_select_time} 147
{html_table} 150
{mailto} example lines followed by the result 152
8.21. {math} 154

8.22. {textformat} 156

9.1. Example of config file syntax 158

11.1. SMARTY_DIR 165

Appending a local plugin dir 167
Multiple $plugins_dir 167
$debugging_ctrl on localhost 168
Array  of config #variables# 171
$compile_id in a virtual host environment 173
append 176
appendByRef 177
assign() 178
assignByRef() 180
clearAllAssign() 181
clearAllCache 182
clearAssign() 183
clearCache() 184
clearCompiledTemplate() 185
clearConfig() 186
compileAllTemplates() 187
compileAllTemplates() 188
configLoad() 189
createData() 190
createTemplate() 192
display() 194
Other display() template resource examples 195
13.18. fetch() 197

Using fetch() to send an email 198
getConfigVars() 199
getRegisteredObject() 200
getTags() 201
getTemplateVars 202
isCached() 203
isCached() with multiple-cache template 204
Loading filter plugins 205
register  a function plugin 208
register  block function plugin 209
register modifier plugin 209
registerResource() 211
templateExists() 212
unregister function plugin 214
unregisterResource() 216
testInstall() 217
Enabling caching 218
Setting $cache_lifetime per cache 219
Enabling $compile_check 219
Using is_cached() 220
Clearing the cache 220
Passing a $cache_id to display() 221
Passing a cache_id to is_cached() 222
Clearing all caches for a particular $cache_id 222
$cache_id groups 223
Preventing a plugin's output from  being cached 224
Preventing a whole passage of a template from being cached 225
Setting security policy by extending the Smarty_Security class 227
Setting security policy by instance of the Smarty_Security class 227
Enable security with the default settings 228
changing Smarty settings by template 228
register  plugins by template 228
Template inheritance example 230
Template inheritance by template resource extends: 231
Stream from PHP 231
Stream from Template 231
Stream Variable 232
Using a registered or assigned object 233
static  class access syntax 234
Using  a template prefilter 234
Using  a template postfilter 235
Using  a template outputfilter 236
Example using MySQL as a cache source 237
Using templates from the $template_dir 238
Using templates from any directory 239
Using templates from windows file paths 239
Using  templates from strings 240
Using template inheritance from the  PHP script 240
Using custom resources 242
Using the default template handler function 243
function  plugin with output 246
function  plugin without output 247
A  simple modifier plugin 248
More  complex modifier plugin 249
block function 250
A  simple compiler function 251
prefilter plugin 252
postfilter plugin 253
An  output filter plugin 254
resource plugin 256
insert plugin 257
Smarty errors 260
PHP parsing errors 260
Other common errors 261
Printing &nbsp; when a variable is empty 262
Assigning a template variable its default value 262
Passing the title variable to the header template 263
Using date_format 264
Converting form date elements back to a timestamp 265
Using {insert} to write a WML Content-Type header 266
componentized template 267
Example of template the Obfuscating an email address 268
Preface
The Philosophy

The Smarty design was largely driven by these goals:

 

clean separation of presentation from application code
 

PHP backend, Smarty template frontend
 

compliment PHP, not replace it
 

fast development/deployment for programmers and designers
 

quick and easy to maintain
 

syntax easy to understand, no PHP knowledge necessary
 

flexibility for custom development
 

security: insulation from PHP
 

free, open source
 

What is Smarty?
Smarty is PHP a framework for separating presentation (HTML/CSS) from application logic (PHP). This implies that PHP code is application logic, and is separated from the presentation.

Two camps of thought

When it comes to templating in PHP, there are basically two camps of thought. The first camp exclaims that "PHP is a template engine". Simply because PHP can mix with presentation doesn't mean it's a preferable choice. The only virtue to this approach is speed from a pure script-execution point of view. However, the PHP syntax is quite ugly and doesn't mix well with tagged markup such as HTML.

The second camp exclaims that presentation should be void of all programming code, and instead use simple tags to indicate where application content is revealed. This approach is common with other development languages, and is also the approach that Smarty takes. The idea is to keep the templates focused squarely on presentation, not application code, and with as little overhead as possible.

Why is separating PHP from templates important?

Two major benefits:

SYNTAX: Templates typically consist of semantic markup such as HTML. PHP syntax works well for application code, but quickly degenerates when mixed with HTML. Smarty's simple {tag} syntax is designed specifically to express presentation. Smarty focuses your templates on presentation and less on "code". This lends to quicker template deployment and easier maintenance. Smarty syntax requires no working knowledge of PHP, and is intuitive for programmers and non-programmers alike.
INSULATION: When PHP is mixed with templates, there are no restrictions on what type of logic can be injected into a template. Smarty insulates the templates from PHP, creating a controlled separation of presentation from business logic. Smarty also has security features that can further enforce restrictions on templates.
Web designers and PHP

A common question: "Web designers have to learn a syntax anyways, why not PHP?". Of course web designers can learn PHP, but this isn't about their ability to learn it. They learn PHP, then start stuffing things into templates that don't belong there (you just handed them a swiss-army knife when they just needed a knife.) You can teach them the rules of application development, but then you may as well   call them developers. Smarty gives web designers exactly the tools they need, and gives developers fine- grained control over those tools.

Implementation is Important

A common problem with Smarty development is poor implementation. If you abuse Smarty fundamentals or come across an application that does (i.e. injecting PHP in templates), you may end up with something worse than what Smarty was intended to resolve. See the Best Practices section on the Smarty website for examples of what to look out for.

How does it work?

Under the hood, Smarty "compiles" (basically copies and converts) the templates into PHP scripts. This happens once when each template is first invoked, and then the compiled versions are used from that point forward. Smarty takes care of this for you, so the template designer just edits the Smarty templates and never has to manage the compiled versions. This approach keeps the templates easy to maintain, and yet keeps execution times extremely fast since the compiled code is just PHP. And of course, all PHP scripts take advantage of PHP op-code caches such as APC.

Template Inheritance

Template inheritance is new to Smarty 3, and it's one of many great new features. Before template inheritance, we managed our templates in pieces such as header and footer templates. This organization lends itself to many problems that require some hoop-jumping, such as managing content within the header/ footer on a per-page basis. With template inheritance, instead of including other templates we maintain our templates as single pages. We can then manipulate blocks of content within by inheriting them. This makes templates intuitive, efficient and easy to manage. See the Template Inheritance section of th Smarty website for more info.

Why not use XML/XSLT syntax?

There are a couple of good reasons. First, Smarty can be used for more than just XML/HTML based templates, such as generating emails, javascript, CSV, and PDF documents. Second, XML/XSLT syntax is even more verbose and fragile than PHP code! It is perfect for computers, but horrible for humans. Smarty is about being easy to read, understand and maintain.

Template Security

Although Smarty insulates you from PHP, you still have the option to use it in certain ways if you wish. Template security forces the restriction of PHP (and select Smarty functions.) This is useful if you have third parties editing templates, and you don't want to unleash the full power of PHP or Smarty to them.

Integration

Sometimes Smarty gets compared to Model-View-Controller (MVC) frameworks. Smarty is not an MVC, it is just the presentation layer, much like the View (V) part of an MVC. As a matter of fact, Smarty   can easily be integrated as the view layer of an MVC. Many of the more popular ones have integration instructions for Smarty, or you may find some help here in the forums and documentation.

Other Template Engines

Smarty is not the only engine following the "Separate Programming Code from Presentation" philosophy. For instance, some Python developers decided that mixing Python with HTML/CSS wasn't such a    great idea, and built some template engines around the same principles such as Django Templates and CheetahTemplate.

What Smarty is Not

Smarty is not meant to be a stand-alone tool for developing websites from scratch. Smarty is a tool to facilitate the presentation layer of your application. You may decide to use an existing framework with Smarty, or you might build your own codebase and use Smarty for the frontend. Either way, Smarty is a great way to decouple presentation from your application code.

Summary

Whether you are using Smarty for a small website or massive enterprise solution, it can accommodate your needs. There are numerous features that make Smarty a great choice:

separation of PHP from HTML/CSS just makes sense
readability for organization and management
security for 3rd party template access
feature completeness, and easily extendable to your own needs
massive user base, Smarty is here to stay
LGPL license for commercial use
100% free to use, open source project
Should I use Smarty?

Smarty's long track record has indicated that it significantly improves the speed of deployment and maintenance of templates. If maintenance is crucial to your application (or business), Smarty is certainly a good fit.

However, Smarty is not a magic bullet. It is a tool for managing presentation. Using Smarty, another template engine, or plain PHP is largely going to be determined by your own requirements and tastes. It is certainly possible to maintain presentation mixed with PHP if you are happy with that. You may not have a need for Smarty if you don't need cleaner template syntax, template inheritance, caching, plugins, security (i.e. insulation from PHP), quicker presentational deployment and easier maintenance. The best approach is to ask lots of questions, install and test Smarty for yourself and make an informed decision for your project.

Part I. Getting Started
Table of Contents
What is Smarty? 3
Installation 5
Requirements 5

Basic Installation 5

Extended Setup 9

Chapter 1. What is Smarty?

Smarty is a template engine for PHP. More specifically, it facilitates a manageable way to separate application logic and content from its presentation. This is best described in a situation where the application programmer and the template designer play different roles, or in most cases are not the same person.

 

For example, let's say you are creating a web page that is displaying a newspaper article.

The article $headline, $tagline, $author and $body are content elements, they contain no information about how they will be presented. They are passed into Smarty by the application.
Then the template designer edits the templates and uses a combination of HTML tags and template tags to format the presentation of these variables with elements such as tables, div's, background colors, font sizes, style sheets, svg etc.
One day the programmer needs to change the way the article content is retrieved, ie a change in application logic. This change does not affect the template designer, the content will still arrive in the template exactly the same.
Likewise, if the template designer wants to completely redesign the templates, this would require no change to the application logic.
Therefore, the programmer can make changes to the application logic without the need to restructure templates, and the template designer can make changes to templates without breaking application logic.
One design goal of Smarty is the separation of business logic and presentation logic.

This means templates can certainly contain logic under the condition that it is for presentation only. Things such as including other templates, alternating table row colors, upper-casing a variable, looping over an array of data and displaying it are examples of presentation logic.
This does not mean however that Smarty forces a separation of business and presentation logic. Smarty has no knowledge of which is which, so placing business logic in the template is your own doing.
Also, if you desire no logic in your templates you certainly can do so by boiling the content down to text and variables only.
 

Some of Smarty's features:

 

It is extremely fast.
It is efficient since the PHP parser does the dirty work.
No template parsing overhead, only compiles once.
It is smart about recompiling only the template files that have changed.
 

You can easily create your own custom functions and variable modifiers, so the template language is extremely extensible.
Configurable template {delimiter} tag syntax, so you can use {$foo}, {{$foo}}, <!--{$foo}--
>, etc.

The {if}..{elseif}..{else}..{/if} constructs are passed to the PHP parser, so the
{if...} expression syntax can be as simple or as complex an evaluation as you like.

What is Smarty?

Allows unlimited nesting of sections, if's etc.
Built-in caching support
Arbitrary template sources
Custom cache handling functions
Template Inheritance for easy management of template content.
Plugin architecture
 

Chapter 2. Installation
Requirements

Smarty requires a web server running PHP 4.0.6 or greater.

Basic Installation

Install the Smarty library files which are in the /libs/ sub directory of the distribution. These are .php files that you SHOULD NOT edit. They are shared among all applications and only get changed when you upgrade to a new version of Smarty.

In the examples below the Smarty tarball has been unpacked to:

/usr/local/lib/Smarty-v.e.r/ for *nix machines
and c:\webroot\libs\Smarty-v.e.r\ for the windows environment.
 

Example 2.1. Required Smarty library files

Smarty-v.e.r/ libs/

Smarty.class.php debug.tpl

sysplugins/* (everything) plugins/* (everything)

Smarty uses a PHP constant [http://php.net/define] named SMARTY_DIR which is the full system file path to the Smarty libs/ directory. Basically, if your application can find the Smarty.class.php file, you do not need to set the SMARTY_DIR as Smarty will figure it out on its own. Therefore, if Smarty.class.php is not in your include_path [http://php.net/ini.core.php#ini.include-path], or you do not supply an absolute path to it in your application, then you must define SMARTY_DIR manually. SMARTY_DIR must include a trailing slash/.

Here's how you create an instance of Smarty in your PHP scripts:

<?php

// NOTE: Smarty has a capital 'S' require_once('Smarty.class.php');

$smarty = new Smarty();

?>
Try running the above script. If you get an error saying the Smarty.class.php file could not be found, you need to do one of the following:

Example 2.2. Set SMARTY_DIR constant manually

<?php

// *nix style (note capital 'S')

define('SMARTY_DIR', '/usr/local/lib/Smarty-v.e.r/libs/');




// windows style

define('SMARTY_DIR', 'c:/webroot/libs/Smarty-v.e.r/libs/');




// hack version example that works on both *nix and windows

// Smarty is assumend to be in 'includes/' dir under current script define('SMARTY_DIR',str_replace("\\","/",getcwd()).'/includes/Smarty-v.e.r/libs/')




require_once(SMARTY_DIR . 'Smarty.class.php');

$smarty = new Smarty();

?>
 

Example 2.3. Supply absolute path to library file

 

<?php

// *nix style (note capital 'S') require_once('/usr/local/lib/Smarty-v.e.r/libs/Smarty.class.php');




// windows style

require_once('c:/webroot/libs/Smarty-v.e.r/libs/Smarty.class.php');




$smarty = new Smarty();

?>
 

 

Example 2.4. Add the library path to the php.ini file

 

 

;;;;;;;;;;;;;;;;;;;;;;;;;

; Paths and Directories ;

;;;;;;;;;;;;;;;;;;;;;;;;;

 

; *nix: "/path1:/path2"

include_path = ".:/usr/share/php:/usr/local/lib/Smarty-v.e.r/libs/"

 

; Windows: "\path1;\path2"

include_path = ".;c:\php\includes;c:\webroot\libs\Smarty-v.e.r\libs\"

 

Example 2.5. Appending the include path in a php script with ini_set() [http://php.net/ini-set]

 

 

 

<?php

// *nix

ini_set('include_path', ini_get('include_path').PATH_SEPARATOR.'/usr/local/lib/Sma

 

// windows

ini_set('include_path', ini_get('include_path').PATH_SEPARATOR.'c:/webroot/lib/Sma

?>

 

 

 

Now that the library files are in place, it's time to setup the Smarty directories for your application:

Smarty requires four directories which are by default named templates/, templates_c/, configs/ and cache/
Each of these are definable by the Smarty class properties $template_dir, $compile_dir,
$config_dir, and $cache_dir respectively

It is highly recommended that you setup a separate set of these directories for each application that will use Smarty
You can verify if your system has the correct access rights for these directories with testInstall().
For our installation example, we will be setting up the Smarty environment for a guest book application. We picked an application only for the purpose of a directory naming convention. You can use the same environment for any application, just replace guestbook/ with the name of your application.

Example 2.6. What the file structure looks like

 

 

/usr/local/lib/Smarty-v.e.r/libs/ Smarty.class.php debug.tpl

sysplugins/* plugins/*

 

/web/www.example.com/

guestbook/ templates/

index.tpl templates_c/ configs/ cache/ htdocs/

index.php

 

 

 

Be sure that you know the location of your web server's document root as a file path. In the following examples, the document root is /web/www.example.com/guestbook/htdocs/. The Smarty

 

directories are only accessed by the Smarty library and never accessed directly by the web browser. Therefore to avoid any security concerns, it is recommended (but not mandatory) to place these directories outside of the web server's document root.

 

You will need as least one file under your document root, and that is the script accessed by the web browser. We will name our script index.php, and place it in a subdirectory under the document root /htdocs/.

 

Smarty will need write access (windows users please ignore) to the and

directories (templates_c/ and cache/), so be sure the web server user account can write to them.

 

Note

This is usually user “nobody” and group “nobody”. For OS X users, the default is user “www” and group “www”. If you are using Apache, you can look in your httpd.conf file to see what user and group are being used.

 

Example 2.7. Permissions and making directories writable

 

 

chown nobody:nobody /web/www.example.com/guestbook/templates_c/ chmod 770 /web/www.example.com/guestbook/templates_c/

 

chown nobody:nobody /web/www.example.com/guestbook/cache/ chmod 770 /web/www.example.com/guestbook/cache/

 

 

 

Note

chmod 770 will be fairly tight security, it only allows user “nobody” and group “nobody” read/ write access to the directories. If you would like to open up read access to anyone (mostly for your own convenience of viewing these files), you can use 775 instead.

 

We need to create the index.tpl file that Smarty will display. This needs to be located in the

.

 

Example 2.8. /web/www.example.com/guestbook/templates/index.tpl

 

 

{* Smarty *}

 

Hello {$name}, welcome to Smarty!

 

 

 

Technical Note

{* Smarty *} is a template comment. It is not required, but it is good practice to start      all your template files with this comment. It makes the file easy to recognize regardless of the file extension. For example, text editors could recognize the file and turn on special syntax highlighting.

 

Now lets edit index.php. We'll create an instance of Smarty, assign() a template variable and

display() the index.tpl file.

 

Example 2.9. Editing /web/www.example.com/docs/guestbook/index.php

 

 

<?php

 

require_once(SMARTY_DIR . 'Smarty.class.php');

 

$smarty = new Smarty();

 

$smarty->template_dir = '/web/www.example.com/guestbook/templates/';

$smarty->compile_dir = '/web/www.example.com/guestbook/templates_c/';

$smarty->config_dir = '/web/www.example.com/guestbook/configs/';

$smarty->cache_dir = '/web/www.example.com/guestbook/cache/';

 

$smarty->assign('name','Ned');

 

//** un-comment the following line to show the debug console

//$smarty->debugging = true;

 

$smarty->display('index.tpl');

 

?>

 

 

 

Note

In our example, we are setting absolute paths to all of the Smarty directories. If /web/ www.example.com/guestbook/ is within your PHP include_path, then these settings are not necessary. However, it is more efficient and (from experience) less error-prone to set them to absolute paths. This ensures that Smarty is getting files from the directories you intended.

 

Now navigate to the index.php file with the web browser. You should see "Hello Ned, welcome to Smarty!"

 

You have completed the basic setup for Smarty!

 

Extended Setup

This is a continuation of the basic installation, please read that first!

 

A slightly more flexible way to setup Smarty is to extend the class [http://php.net/ref.classobj] and initialize your Smarty environment. So instead of repeatedly setting directory paths, assigning the same vars, etc., we can do that in one place.

 

Lets create a new directory /php/includes/guestbook/ and make a new file called setup.php. In our example environment, /php/includes is in our include_path. Be sure you set this up too, or use absolute file paths.

 

Example 2.10. /php/includes/guestbook/setup.php

 

 

<?php

 

// load Smarty library require('Smarty.class.php');

 

// The setup.php file is a good place to load

// required application library files, and you

// can do that right here. An example:

// require('guestbook/guestbook.lib.php'); class Smarty_GuestBook extends Smarty {

function Smarty_GuestBook()

{

 

// Class Constructor.

// These automatically get set with each new instance. parent:: construct();

$this->template_dir = '/web/www.example.com/guestbook/templates/';

$this->compile_dir = '/web/www.example.com/guestbook/templates_c/';

$this->config_dir = '/web/www.example.com/guestbook/configs/';

$this->cache_dir = '/web/www.example.com/guestbook/cache/';

 

$this->caching = Smarty::CACHING_LIFETIME_CURRENT;

$this->assign('app_name', 'Guest Book');

}

 

}

?>

 

 

 

Now lets alter the index.php file to use setup.php:

 

Example 2.11. /web/www.example.com/guestbook/htdocs/index.php

 

 

<?php require('guestbook/setup.php');

$smarty = new Smarty_GuestBook();

 

$smarty->assign('name','Ned');

 

$smarty->display('index.tpl');

?>

 

 

 

Now you see it is quite simple to bring up an instance of Smarty, just use Smarty_GuestBook() which automatically initializes everything for our application.

 

Part II. Smarty For Template Designers

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

Table of Contents

Basic Syntax 16
Comments 16

Variables 18

Functions 20

Attributes 20

Embedding Vars in Double Quotes 21

Math 22

Escaping Smarty Parsing 23

Variables 26
Variables  assigned from PHP 26

Associative arrays 27

Array indexes 28

Objects 29

Variable scopes 30

Variables loaded from config files 31

{$smarty} reserved variable 33

Request variables 33

{$smarty.now} 34

{$smarty.const} 34

{$smarty.capture} 34

{$smarty.config} 35

{$smarty.section} 35

{$smarty.template} 35

{$smarty.current_dir} 35

{$smarty.version} 35

{$smarty.block.child} 35

{$smarty.block.parent} 35

{$smarty.ldelim}, {$smarty.rdelim} 35

Variable Modifiers 36
capitalize 37

cat 38

count_characters 39

count_paragraphs 40

count_sentences 41

count_words 42

date_format 43

default 46

escape 47

indent 49

lower 51

nl2br 51

regex_replace 52

replace 53

spacify 54

string_format 55

strip 56

strip_tags 57

truncate 58

upper 60

wordwrap 61

Combining Modifiers 64
Built-in Functions 65
{$var=...} 65

{append} 67

{assign} 68

{block} 71

{call} 76

{capture} 78

{config_load} 80

{debug} 83

{extends} 83

{for} 84

{foreach},{foreachelse} 86

@index 90

@iteration 91

@first 92

@last 93

@show 93

@total 94

{function} 94

{if},{elseif},{else} 96

{include} 98

{include_php} 102

{insert} 103

{ldelim},{rdelim} 105

{literal} 107

{nocache} 107

{php} 108

{section},{sectionelse} 109

.index 116

.index_prev 117

.index_next 117

.iteration 118

.first 120

.last 120

.rownum 120

.loop 120

.show 121

.total 122

{strip} 122

{while} 123

Custom Functions 125
{counter} 125

{cycle} 126

{eval} 127

{fetch} 129

{html_checkboxes} 130

{html_image} 133

{html_options} 134

{html_radios} 138

{html_select_date} 141

{html_select_time} 145

{html_table} 148

{mailto} 151

{math} 152

{textformat} 155

Config Files 158
Debugging Console 160
 

Chapter 3. Basic Syntax

All Smarty template tags are enclosed within delimiters. By default these are { and }, but they can be changed.

 

For the examples in this manual, we will assume that you are using the default delimiters. In Smarty,   all content outside of delimiters is displayed as static content, or unchanged. When Smarty encounters template tags, it attempts to interpret them, and displays the appropriate output in their place.

 

Comments

Template comments are surrounded by asterisks, and that is surrounded by the delimiter tags like so:

 

 

 

{* this is a comment *}

 

 

 

Smarty comments are NOT displayed in the final output of the template, unlike <!-- HTML comments

-->. These are useful for making internal notes in the templates which no one will see ;-)

 

Example 3.1. Comments within a template

{* I am a Smarty comment, I don't exist in the compiled output *}

<html>

<head>

<title>{$title}</title>

</head>

<body>

 

{* another single line smarty comment *}

<!-- HTML comment that is sent to the browser -->

 

{* this multiline smarty comment is

not sent to browser

*}

 

{********************************************************* Multi line comment block with credits block

@ author: bg@example.com

@ maintainer: support@example.com

@ para: var that sets block style

@ css: the style output

**********************************************************}

 

{* The header file with the main logo and stuff *}

{include file='header.tpl'}

 

 

{* Dev note: the $includeFile var is assigned in foo.php script *}

<!-- Displays main content block -->

{include file=$includeFile}

 

{* this <select> block is redundant *}

{*

<select name="company">

{html_options options=$vals selected=$selected_id}

</select>

*}

 

<!-- Show header from affiliate is disabled -->

{* $affiliate|upper *}

 

{* you cannot nest comments *}

{*

<select name="company">

{* <option value="0">-- none -- </option> *}

{html_options options=$vals selected=$selected_id}

</select>

*}

 

</body>

</html>

 

Variables

Template variables start with the $dollar sign. They can contain numbers, letters and underscores, much like a PHP variable [http://php.net/language.variables]. You can reference arrays by index numerically or non-numerically. Also reference object properties and methods.

 

Config file variables are an exception to the $dollar syntax and are instead referenced with surrounding #hashmarks#, or via the variable.

{* display the server variable "SERVER_NAME" ($_SERVER['SERVER_NAME'])*}

{$smarty.server.SERVER_NAME}

 

Math and embedding tags: Basic Syntax

{$x+$y} // will output the sum of x and y.

{Eaxsasmigpnle v3a.2r.=Vfaoroiavballesue=$x+$y} // in attributes

{$foo[$x+3]} // as array index

{$foo={counter}+3} // tags within tags

{$foo="this is message {counter}"} // tags within double quoted strings Defining Arrays:

{assign var=foo value=[1,2,3]}

{assign var=foo value=['y'=>'yellow','b'=>'blue']}

{assign var=foo value=[1,[9,8],3]} // can be nested Short variable assignment:

{$foo=$bar+2}

{$foo = strlen($bar)} // function in assignment

{$foo = myfunct( ($x+$y)*3 )} // as function parameter

{$foo.bar=1} // assign to specific array element

{$foo.bar.baz=1}

{$foo[]=1} // appending to an array

 

Smarty "dot" syntax (note: embedded {} are used to address ambiguities):

 

{$foo.a.b.c}

=>

$foo['a']['b']['c']

 

{$foo.a.$b.c}

=>

$foo['a'][$b]['c']

//

with

variable index

{$foo.a.{$b+4}.c}

=>

$foo['a'][$b+4]['c']

//

with

expression as index

{$foo.a.{$b.c}}

=>

$foo['a'][$b['c']]

//

with

nested index

 

PHP-like syntax, alternative to "dot" syntax:

 

{$foo[1]} // normal access

{$foo['bar']}

{$foo['bar'][1]}

{$foo[$x+$x]} // index may contain any expression

{$foo[$bar[1]]} // nested index

{$foo[section_name]} // smarty {section} access, not array access! Variable variables:

$foo // normal variable

$foo_{$bar} // variable name containing other variable

$foo_{$x+$y} // variable name containing expressions

$foo_{$bar}_buh_{$blar} // variable name with multiple segments

{$foo_{$x}} // will output the variable $foo_1 if $x has a value of 1

 

Object chaining:

 

{$object->method1($x)->method2($y)} Direct PHP function access:

{time()}

 

Note

Although Smarty can handle some very complex expressions and syntax, it is a good rule of thumb to keep the template syntax minimal and focused on presentation. If you find your template syntax getting too complex, it may be a good idea to move the bits that do not deal explicitly with presentation to PHP by way of plugins or modifiers.

 

Request variables such as $_GET, $_SESSION, etc are available via the reserved variable. See also , config variables {assign} and assign().

Functions

Every Smarty tag either prints a  variable  or  invokes  some  sort  of  function.  These  are  processed and displayed by enclosing the function and its attributes within delimiters like so: {funcname attr1="val1" attr2="val2"}.

 

Example 3.3. function syntax

 

 

{config_load file="colors.conf"}

 

{include file="header.tpl"}

{insert file="banner_ads.tpl" title="My Site"}

 

{if $logged_in}

Welcome, <span style="color:{#fontColor#}">{$name}!</span>

{else}

hi, {$name}

{/if}

 

{include file="footer.tpl"}

 

 

 

Both built-in functions and custom functions have the same syntax within templates.
 

Built-in functions are the inner workings of Smarty, such as {if}, {section} and {strip}. There should be no need to change or modify them.
 

Custom functions are additional functions implemented via plugins. They can be modified to your liking, or you can create new ones. {html_options} is an example of a custom function.
 

See also registerPlugin()

Attributes

Most of the functions take attributes that specify or modify their behavior. Attributes to Smarty functions are much like HTML attributes. Static values don't have to be enclosed in quotes, but it is required for literal strings. Variables with or without modifers may also be used, and should not be in quotes. You can even use PHP function results, plugin results and complex expressions.

 

Some attributes require boolean values (TRUE or FALSE). These can be specified as true and false. If an attribute has no value assigned it gets the default boolean value of true.

 

Example 3.4. function attribute syntax

 

 

{include file="header.tpl"}

 

{include file="header.tpl" nocache} // is equivalent to nocache=true

 

{include file="header.tpl" attrib_name="attrib value"}

 

{include file=$includeFile}

 

{include file=#includeFile# title="My Title"}

 

{assign var=foo value={counter}} // plugin result

 

{assign var=foo value=substr($bar,2,5)} // PHP function result

 

{assign var=foo value=$bar|strlen} // using modifer

 

{assign var=foo value=$buh+$bar|strlen} // more complex expresiion

 

{html_select_date display_days=true}

 

{mailto address="smarty@example.com"}

 

<select name="company_id">

{html_options options=$companies selected=$company_id}

</select>

 

 

 

Note

Although Smarty can handle some very complex expressions and syntax, it is a good rule of thumb to keep the template syntax minimal and focused on presentation. If you find your template syntax getting too complex, it may be a good idea to move the bits that do not deal explicitly with presentation to PHP by way of plugins or modifiers.

 

Embedding Vars in Double Quotes

Smarty will recognize assigned variables embedded in "double quotes" so long as the variable name contains only numbers, letters and under_scores. See naming [http://php.net/language.variables] for more detail.
 

With any other characters, for example a .period or $object>reference, then the variable must be surrounded by `backticks`.
In addition Smarty3 does allow embedded Smarty tags in double quoted strings. This is usefull if you want to include variables with modifers, plugin or PHP function results.
 

Example 3.5. Syntax examples

 

 

{func var="test $foo test"} // sees $foo

{func var="test $foo_bar test"} // sees $foo_bar

{func var="test `$foo[0]` test"} // sees $foo[0]

{func var="test `$foo[bar]` test"} // sees $foo[bar]

{func var="test $foo.bar test"} // sees $foo (not $foo.bar)

{func var="test `$foo.bar` test"} // sees $foo.bar

{func var="test `$foo.bar` test"|escape} // modifiers outside quotes!

{func var="test {$foo|escape} test"} // modifiers inside quotes!

{func var="test {time()} test"} // PHP function result

{func var="test {counter} test"} // plugin result

{func var="variable foo is {if !$foo}not {/if} defined"} // Smarty block function

 

 

 

Example 3.6. Examples

 

 

{* will replace $tpl_name with value *}

{include file="subdir/$tpl_name.tpl"}

 

{* does NOT replace $tpl_name *}

{include file='subdir/$tpl_name.tpl'} // vars require double quotes!

 

{* must have backticks as it contains a dot "." *}

{cycle values="one,two,`$smarty.config.myval`"}

 

{* must have backticks as it contains a dot "." *}

{include file="`$module.contact`.tpl"}

 

{* can use variable with dot syntax *}

{include file="`$module.$view`.tpl"}

 

 

 

Note

Although Smarty can handle some very complex expressions and syntax, it is a good rule of thumb to keep the template syntax minimal and focused on presentation. If you find your template syntax getting too complex, it may be a good idea to move the bits that do not deal explicitly with presentation to PHP by way of plugins or modifiers.

 

See also escape.

 

Math

Math can be applied directly to variable values.

 

Example 3.7. math examples

 

 

{$foo+1}

 

{$foo*$bar}

 

{* some more complicated examples *}

 

{$foo->bar-$bar[1]*$baz->foo->bar()-3*7}

 

{if ($foo+$bar.test%$baz*134232+10+$b+10)}

 

{$foo|truncate:"`$fooTruncCount/$barTruncFactor-1`"}

 

{assign var="foo" value="`$foo+$bar`"}

 

 

 

Note

Although Smarty can handle some very complex expressions and syntax, it is a good rule of thumb to keep the template syntax minimal and focused on presentation. If you find your template syntax getting too complex, it may be a good idea to move the bits that do not deal explicitly with presentation to PHP by way of plugins or modifiers.

 

Escaping Smarty Parsing

It is sometimes desirable or even necessary to have Smarty ignore sections it would otherwise parse. A classic example is embedding Javascript or CSS code in a template. The problem arises as those languages use the { and } characters which are also the default delimiters for Smarty.

 

Note

A good practice for avoiding escapement altogether is by separating your Javascript/CSS into their own files and use standard HTML methods to access them. This will also take advantage of browser script caching. When you need to embed Smarty variables/functions into your Javascript/ CSS, then the following applies.

 

In Smarty templates, the { and } braces will be ignored so long as they are surrounded by white space. This behavior can be disabled by setting the Smarty class variable to false.

 

Example 3.8. Using the auto-literal feature

 

 

<script>

// the following braces are ignored by Smarty

// since they are surrounded by whitespace function foobar {

alert('foobar!');

}

// this one will need literal escapement

{literal}

function bazzy {alert('foobar!');}

{/literal}

</script>

 

 

 

{literal}..{/literal} blocks are used for escaping blocks of template logic. You can also escape the braces individually with {ldelim},{rdelim} tags or

{$smarty.ldelim},{$smarty.rdelim} variables.

 

Smarty's default delimiters { and } cleanly represent presentational content. However if another set       of delimiters suit your needs better, you can change them with Smarty's and

values.

 

Note

Changing delimiters affects ALL template syntax and escapement. Be sure to clear out cache and compiled files if you decide to change them.

 

Example 3.9. changing delimiters example

 

 

<?php

 

$smarty->left_delimiter = '<!--{';

$smarty->right_delimiter = '}-->';

 

$smarty->assign('foo', 'bar');

$smarty->assign('name', 'Albert');

$smarty->display('example.tpl');

 

?>

 

 

 

Where the template is:

 

 

 

Welcome <!--{$name}--> to Smarty

<script language="javascript"> var foo = <!--{$foo}-->; function dosomething() {

alert("foo is " + foo);

}

dosomething();

</script>

 

 

Chapter 4. Variables

Smarty has several different types of variables. The type of the variable depends on what symbol it is prefixed or enclosed within.

 

Variables in Smarty can be either displayed directly or used as arguments for functions, attributes and modifiers, inside conditional expressions, etc. To print a variable, simply enclose it in the delimiters so that it is the only thing contained between them.

 

Example 4.1. Example variables

 

 

{$Name}

 

{$product.part_no} <b>{$product.description}</b>

 

{$Contacts[row].Phone}

 

<body bgcolor="{#bgcolor#}">

 

 

 

Note

An easy way to examine assigned Smarty variables is with the debugging console.

 

Variables assigned from PHP

Assigned variables that are referenced by preceding them with a dollar ($) sign.

 

Example 4.2. Assigned variables

 

PHP code

 

 

 

<?php

 

$smarty = new Smarty();

 

$smarty->assign('firstname', 'Doug');

$smarty->assign('lastname', 'Evans');

$smarty->assign('meetingPlace', 'New York');

 

$smarty->display('index.tpl');

 

?>

 

 

index.tpl source:

 

 

Hello {$firstname} {$lastname}, glad to see you can make it.

<br />

{* this will not work as $variables are case sensitive *} This weeks meeting is in {$meetingplace}.

{* this will work *}

This weeks meeting is in {$meetingPlace}.

 

 

 

This above would output:

 

 

 

Hello Doug Evans, glad to see you can make it.

<br />

This weeks meeting is in .

This weeks meeting is in New York.

 

 

 

Associative arrays

You can also reference associative array variables by specifying the key after a dot "." symbol.

 

Example 4.3. Accessing associative array variables

 

 

<?php

$smarty->assign('Contacts', array('fax' => '555-222-9876',

'email' => 'zaphod@slartibartfast.example.com', 'phone' => array('home' => '555-444-3333',

'cell' => '555-111-1234')

)

);

$smarty->display('index.tpl');

?>

 

 

 

index.tpl source:

 

 

{$Contacts.fax}<br />

{$Contacts.email}<br />

{* you can print arrays of arrays as well *}

{$Contacts.phone.home}<br />

{$Contacts.phone.cell}<br />

 

 

 

this will output:

 

 

 

555-222-9876<br />

zaphod@slartibartfast.example.com<br /> 555-444-3333<br />

555-111-1234<br />

 

 

 

Array indexes

You can reference arrays by their index, much like native PHP syntax.

 

Example 4.4. Accessing arrays by index

 

 

<?php

$smarty->assign('Contacts', array(

'555-222-9876',

'zaphod@slartibartfast.example.com', array('555-444-3333',

'555-111-1234')

));

$smarty->display('index.tpl');

?>

 

 

 

index.tpl source:

 

 

{$Contacts[0]}<br />

{$Contacts[1]}<br />

{* you can print arrays of arrays as well *}

{$Contacts[2][0]}<br />

{$Contacts[2][1]}<br />

 

 

 

This will output:

 

 

 

555-222-9876<br />

zaphod@slartibartfast.example.com<br /> 555-444-3333<br />

555-111-1234<br />

 

 

 

Objects

Properties of objects assigned from PHP can be referenced by specifying the property name after the -

> symbol.

 

Example 4.5. Accessing object properties

 

 

name: {$person->name}<br /> email: {$person->email}<br />

 

 

 

this will output:

 

 

 

name: Zaphod Beeblebrox<br />

email: zaphod@slartibartfast.example.com<br />

 

 

 

Variable scopes

You have the choice to assign variables to the scope of the main Smarty object, data objects created  with createData(), and template objects created with createTemplate(). These objects can be chained. A template sees all the variables of its own object and all variables assigned to the objects in its chain of parent objects.

 

By default templates which are rendered by $smarty->display(...) or $smarty-

>fetch(...) calls are automatically linked to the Smarty object variable scope.

 

By assigning variables to individual data or template objects you have full control which variables can be seen by a template.

 

Example 4.6. Variable scope examples

 

 

 

// assign variable to Smarty object scope

$smarty->assign('foo','smarty');

 

// assign variables to data object scope

$data = $smarty->createData();

$data->assign('foo','data');

$data->assign('bar','bar-data');

 

// assign variables to other data object scope

$data2 = $smarty->createData($data);

$data2->assign('bar','bar-data2');

 

// assign variable to template object scope

$tpl = $smarty->createTemplate('index.tpl');

$tpl->assign('bar','bar-template');

 

// assign variable to template object scope with link to Smarty object

$tpl2 = $smarty->createTemplate('index.tpl',$smarty);

$tpl2->assign('bar','bar-template2');

 

// This display() does see $foo='smarty' from the $smarty object

$smarty->display('index.tpl');

 

// This display() does see $foo='data' and $bar='bar-data' from the data object $d

$smarty->display('index.tpl',$data);

 

// This display() does see $foo='data' from the data object $data

// and $bar='bar-data2' from the data object $data2

$smarty->display('index.tpl',$data2);

 

// This display() does see $bar='bar-template' from the template object $tpl

$tpl->display(); // or $smarty->display($tpl);

 

// This display() does see $bar='bar-template2' from the template object $tpl2

// and $foo='smarty' form the Smarty object $foo

$tpl2->display(); // or $smarty->display($tpl2);

 

 

 

See also assign(), createData() and createTemplate().

 

Variables loaded from config files

Variables that are loaded from the config files are referenced by enclosing them within #hash_marks#, or with the smarty variable . The later syntax is useful for embedding into quoted attribute values, or accessing variable values such as $smarty.config.$foo.

 

EExxaammplpe lceon4f.i7g.fciloe n- ffiogov.acroinafb:les

pageTitle = "This is mine" bodyBgColor = '#eeeeee' tableBorderSize = 3 tableBgColor = "#bbbbbb" rowBgColor = "#cccccc"

A template demonstrating the method:

 

{config_load file='foo.conf'}

<html>

<title>{#pageTitle#}</title>

<body bgcolor="{#bodyBgColor#}">

<table border="{#tableBorderSize#}" bgcolor="{#tableBgColor#}">

<tr bgcolor="{#rowBgColor#}">

<td>First</td>

<td>Last</td>

<td>Address</td>

</tr>

</table>

</body>

</html>

A template demonstrating the method:

 

{config_load file='foo.conf'}

<html>

<title>{$smarty.config.pageTitle}</title>

<body bgcolor="{$smarty.config.bodyBgColor}">

<table border="{$smarty.config.tableBorderSize}" bgcolor="{$smarty.config.tableBgC

<tr bgcolor="{$smarty.config.rowBgColor}">

<td>First</td>

<td>Last</td>

<td>Address</td>

</tr>

</table>

</body>

</html>

Both examples would output:

 

<html>

<title>This is mine</title>

<body bgcolor="#eeeeee">

<table border="3" bgcolor="#bbbbbb">

<tr bgcolor="#cccccc">

<td>First</td>

<td>Last</td>

<td>Address</td>

</tr>

</table>

</body>

</html>

 

Config file variables cannot be used until after they are loaded in from a config file. This procedure is explained later in this document under {config_load}.

See also variables and $smarty reserved variables

{$smarty} reserved variable

The PHP reserved variable can be used to access several environment and request variables. The full list of them follows.

Request variables

The request variables [http://php.net/reserved.variables] such as $_GET, $_POST,

$_COOKIE,    $_SERVER,    $_ENV  and $_SESSION (see $request_vars_order and

$request_use_auto_globals) can be accessed as demonstrated in the examples below:

 

Example 4.8. Displaying request variables

 

 

 

{* display value of page from URL ($_GET) http://www.example.com/index.php?page=fo

{$smarty.get.page}

 

{* display the variable "page" from a form ($_POST['page']) *}

{$smarty.post.page}

 

{* display the value of the cookie "username" ($_COOKIE['username']) *}

{$smarty.cookies.username}

 

{* display the server variable "SERVER_NAME" ($_SERVER['SERVER_NAME'])*}

{$smarty.server.SERVER_NAME}

 

{* display the system environment variable "PATH" *}

{$smarty.env.PATH}

 

{* display the php session variable "id" ($_SESSION['id']) *}

{$smarty.session.id}

 

{* display the variable "username" from merged get/post/cookies/server/env *}

{$smarty.request.username}

 

 

 

Note

For historical reasons is short-hand for

.

 

 

 

<a href="{$SCRIPT_NAME}?page=smarty">click me</a>

<a href="{$smarty.server.SCRIPT_NAME}?page=smarty">click me</a>

 

Note

Although Smarty provides direct access to PHP super globals for convenience, it should be used with caution. Specifically, GET and POST and REQUEST are commonly used for presentation purposes, but directly accessing SERVER, ENV, COOKIE and SESSION vars is typically avoided, as this is mixing underlying application code structure into the templates. A good practice is to assign specific needed values to template vars.

 

{$smarty.now}

The current timestamp [http://php.net/function.time] can be accessed with . The value reflects the number of seconds passed since the so-called Epoch on January 1, 1970, and can be passed directly to the date_format modifier for display. Note that time() [http://php.net/function.time] is called on each invocation; eg a script that takes three seconds to execute with a call to at start and end will show the three second difference.

 

 

 

{* use the date_format modifier to show current date and time *}

{$smarty.now|date_format:'%Y-%m-%d %H:%M:%S'}

 

 

 

{$smarty.const}

You can access PHP constant values directly. See also smarty constants.

 

 

 

<?php

// the constant defined in php define('MY_CONST_VAL','CHERRIES');

?>

 

 

Output the constant in a template with

 

 

 

{$smarty.const.MY_CONST_VAL}

 

 

Note

Although Smarty provides direct access to PHP constants for convenience, it is typically avoided as this is mixing underlying application code structure into the templates. A good practice is to assign specific needed values to template vars.

 

{$smarty.capture}

Template output captured via the built-in {capture}..{/capture} function can be accessed using the variable. See the {capture} page for more information.

 

{$smarty.config}

 

 

{$smarty.section}

variable can be used to refer to loaded config variables. is a synonym for . See the {config_load} page for more info.

 

The variables can be used to refer to {section} loop properties. These have some very useful values such as .first, .index, etc.

Note

The {$smarty.foreach} variable is no longer used with the new {foreach} syntax, but is still supported with Smarty 2.x style foreach syntax.

{$smarty.template}

Returns the name of the current template being processed (without the directory.)

 

{$smarty.current_dir}

Returns the name of the directory for the current template being processed.

 

{$smarty.version}

Returns the version of Smarty the template was compiled with.

 

 

 

<div id="footer">Powered by Smarty {$smarty.version}</div>

 

 

{$smarty.block.child}

Returns block text from child template. See Template interitance.

 

{$smarty.block.parent}

Returns block text from parent template. See Template interitance

 

{$smarty.ldelim}, {$smarty.rdelim}

These variables are used for printing the left-delimiter and right-delimiter value literally, the same as

{ldelim},{rdelim}.

See also assigned variables and config variables

 

 

Chapter 5. Variable Modifiers

Variable modifiers can be applied to variables, custom functions or strings. To apply a modifier, specify the value followed by a | (pipe) and the modifier name. A modifier may accept additional parameters that affect its behavior. These parameters follow the modifer name and are separated by a : (colon). Also, all php-functions can be used as modifiers implicitly (more below) and modifiers can be combined.

 

Example 5.1. Modifier examples

 

 

{* apply modifier to a variable *}

{$title|upper}

 

{* modifier with parameters *}

{$title|truncate:40:"..."}

 

{* apply modifier to a function parameter *}

{html_table loop=$myvar|upper}

 

{* with parameters *}

{html_table loop=$myvar|truncate:40:"..."}

 

{* apply modifier to literal string *}

{"foobar"|upper}

 

{* using date_format to format the current date *}

{$smarty.now|date_format:"%Y/%m/%d"}

 

{* apply modifier to a custom function *}

{mailto|upper address="smarty@example.com"}

 

{* using php's str_repeat *}

{"="|str_repeat:80}

 

{* php's count *}

{$myArray|@count}

 

{* this will uppercase and truncate the whole array *}

<select name="name_id">

{html_options output=$my_array|upper|truncate:20}

</select>

 

 

 

Modifiers can be applied to any type of variables, including arrays and objects.
 

Note

The default behavior was changed with Smarty 3. In Smarty 2.x, you had to use an "@" symbol to apply a modifier to an array, such as {$articleTitle|@count}. With Smarty 3, the "@" is no longer necessary, and is ignored.

 

If you want a modifier to apply to each individual item of an array, you will either need to loop the array in the template, or provide for this functionality inside your modifier function.

 

Modifiers   are   autoloaded from the or can be registered explicitly with the registerPlugin() function. The later is useful for sharing a function between php scripts and smarty templates.
 

All php-functions can be used as modifiers implicitly, as demonstrated in the example above. However, using php-functions as modifiers has two little pitfalls:
 

First - sometimes the order of the function-parameters is not the desirable one. Formatting $foo with {"%2.f"|sprintf:$foo} actually works, but asks for the more intuitive, like {$foo| string_format:"%2.f"} that is provided by the Smarty distribution.
 

Secondly - if security is enabled, all php-functions that are to be used as modifiers have to be declared trusted in the property of the securty policy. See the Security section for details.
 

See also registerPlugin(), combining modifiers. and extending smarty with plugins

 

capitalize

This is used to capitalize the first letter of all words in a variable. This is similar to the PHP ucwords()

[http://php.net/ucwords] function.

 

 

Parameter Position

Type

Required

Default

Description

1

boolean

No

FALSE

This determines whether or not words with digits will be uppercased

 

Example 5.2. capitalize

 

 

<?php

 

$smarty->assign('articleTitle', 'next x-men film, x3, delayed.');

 

?>

 

 

 

Where the template is:

 

 

 

{$articleTitle}

{$articleTitle|capitalize}

{$articleTitle|capitalize:true}

 

 

 

Will output:

 

 

 

next x-men film, x3, delayed. Next X-Men Film, x3, Delayed. Next X-Men Film, X3, Delayed.

 

 

 

 

cat

See also lower and upper

 

This value is concatenated to the given variable.

 

 

Parameter Position

Type

Required

Default

Description

1

string

No

empty

This value to catenate to the given variable.

 

Example 5.3. cat

 

 

<?php

 

$smarty->assign('articleTitle', "Psychics predict world didn't end");

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle|cat:' yesterday.'}

 

 

 

Will output:

 

 

 

Psychics predict world didn't end yesterday.

 

 

 

count_characters

This is used to count the number of characters in a variable.

 

 

Parameter Position

Type

Required

Default

Description

1

boolean

No

FALSE

This determines whether or not to include whitespace characters in the count.

 

Example 5.4. count_characters

 

 

<?php

 

$smarty->assign('articleTitle', 'Cold Wave Linked to Temperatures.');

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|count_characters}

{$articleTitle|count_characters:true}

 

 

 

Will output:

 

 

 

Cold Wave Linked to Temperatures. 29

33

 

 

 

See also count_words, count_sentences and count_paragraphs.

 

count_paragraphs

This is used to count the number of paragraphs in a variable.

 

Example 5.5. count_paragraphs

 

 

<?php

 

$smarty->assign('articleTitle',

"War Dims Hope for Peace. Child's Death Ruins Couple's Holiday.\n Man is Fatally Slain. Death Causes Loneliness, Feeling of Isolati

);

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|count_paragraphs}

 

 

 

Will output:

 

 

 

War Dims Hope for Peace. Child's Death Ruins Couple's Holiday.

 

Man is Fatally Slain. Death Causes Loneliness, Feeling of Isolation. 2

 

 

 

See also count_characters, count_sentences and count_words.

 

count_sentences

This is used to count the number of sentences in a variable.

 

Example 5.6. count_sentences

 

 

<?php

 

$smarty->assign('articleTitle',

'Two Soviet Ships Collide - One Dies. Enraged Cow Injures Farmer with Axe.'

);

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|count_sentences}

 

 

 

Will output:

 

 

 

Two Soviet Ships Collide - One Dies. Enraged Cow Injures Farmer with Axe. 2

 

 

 

See also count_characters, count_paragraphs and count_words.

 

count_words

This is used to count the number of words in a variable.

 

Example 5.7. count_words

 

 

<?php

 

$smarty->assign('articleTitle', 'Dealers Will Hear Car Talk at Noon.');

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|count_words}

 

 

 

This will output:

 

 

 

Dealers Will Hear Car Talk at Noon. 7

 

 

 

See also count_characters, count_paragraphs and count_sentences.

date_format

This formats a date and time into the given strftime() [http://php.net/strftime] format. Dates can  be passed to Smarty as unix timestamps [http://php.net/function.time], mysql timestamps or any string made up of month day year, parsable by php's strtotime() [http://php.net/strtotime]. Designers can then use date_format to have complete control of the formatting of the date. If the date passed to date_format is empty and a second parameter is passed, that will be used as the date to format.

 

Parameter Position

Type

Required

Default

Description

1

string

No

%b %e, %Y

This is the format for the outputted date.

2

string

No

n/a

This is the default date if the input is empty.

Note

Since Smarty-2.6.10 numeric values passed to date_format are always (except for mysql timestamps, see below) interpreted as a unix timestamp.

 

Before Smarty-2.6.10  numeric  strings  that  where  also  parsable  by  strtotime() in  php (like YYYYMMDD) where sometimes (depending on the underlying implementation of strtotime()) interpreted as date strings and NOT as timestamps.

The only exception are mysql timestamps: They are also numeric only and 14 characters long (YYYYMMDDHHMMSS), mysql timestamps have precedence over unix timestamps.

Programmers note

date_format is essentially a wrapper to PHP's strftime() [http://php.net/strftime] function. You may have more or less conversion specifiers available depending on your system's strftime() [http://php.net/strftime] function where PHP was compiled. Check your system's manpage for a full list of valid specifiers. However, a few of the specifiers are emulated on Windows. These are: %D, %e, %h, %l, %n, %r, %R, %t, %T.

 

Example 5.8. date_format

 

 

<?php

 

$config['date'] = '%I:%M %p';

$config['time'] = '%H:%M:%S';

$smarty->assign('config', $config);

$smarty->assign('yesterday', strtotime('-1 day'));

 

?>

 

 

 

This template uses to get the current time:

 

 

 

{$smarty.now|date_format}

{$smarty.now|date_format:"%D"}

{$smarty.now|date_format:$config.date}

{$yesterday|date_format}

{$yesterday|date_format:"%A, %B %e, %Y"}

{$yesterday|date_format:$config.time}

 

 

 

This above will output:

 

 

 

Jan 1, 2022 01/01/22

02:33 pm

Dec 31, 2021

Monday, December 1, 2021

14:33:00

 

 

date_format conversion specifiers:

 

%a - abbreviated weekday name according to the current locale
 

%A - full weekday name according to the current locale
 

%b - abbreviated month name according to the current locale
 

%B - full month name according to the current locale
 

%c - preferred date and time representation for the current locale
 

%C - century number (the year divided by 100 and truncated to an integer, range 00 to 99)
 

%d - day of the month as a decimal number (range 01 to 31)
 

%D - same as %m/%d/%y
 

%e - day of the month as a decimal number, a single digit is preceded by a space (range 1 to 31)
 

%g - Week-based year within century [00,99]
 

%G - Week-based year, including the century [0000,9999]
 

%h - same as %b
 

%H - hour as a decimal number using a 24-hour clock (range 00 to 23)
 

%I - hour as a decimal number using a 12-hour clock (range 01 to 12)
 

%j - day of the year as a decimal number (range 001 to 366)
 

%k - Hour (24-hour clock) single digits are preceded by a blank. (range 0 to 23)
 

%l - hour as a decimal number using a 12-hour clock, single digits preceeded by a space (range 1 to 12)
 

%m - month as a decimal number (range 01 to 12)
 

%M - minute as a decimal number
 

%n - newline character
 

%p - either `am' or `pm' according to the given time value, or the corresponding strings for the current locale
 

%r - time in a.m. and p.m. notation
 

%R - time in 24 hour notation
 

%S - second as a decimal number
 

%t - tab character
 

%T - current time, equal to %H:%M:%S
 

%u - weekday as a decimal number [1,7], with 1 representing Monday
 

%U - week number of the current year as a decimal number, starting with the first Sunday as the first day of the first week
 

%V - The ISO 8601:1988 week number of the current year as a decimal number, range 01 to 53, where week 1 is the first week that has at least 4 days in the current year, and with Monday as the first day  of the week.
 

%w - day of the week as a decimal, Sunday being 0
 

%W - week number of the current year as a decimal number, starting with the first Monday as the first day of the first week
 

%x - preferred date representation for the current locale without the time
 

%X - preferred time representation for the current locale without the date
 

%y - year as a decimal number without a century (range 00 to 99)
 

%Y - year as a decimal number including the century
 

%Z - time zone or name or abbreviation
 

%% - a literal `%' character
 

See also , strftime() [http://php.net/strftime], {html_select_date} and the date tips page.

 

default

This is used to set a default value for a variable. If the variable is unset or an empty string, the given default value is printed instead. Default takes the one argument.

 

 

Parameter Position

Type

Required

Default

Description

1

string

No

empty

This is the default value   to    output if the variable is empty.

 

Example 5.9. default

 

 

<?php

 

$smarty->assign('articleTitle', 'Dealers Will Hear Car Talk at Noon.');

$smarty->assign('email', '');

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle|default:'no title'}

{$myTitle|default:'no title'}

{$email|default:'No email address available'}

 

 

 

Will output:

 

 

 

Dealers Will Hear Car Talk at Noon. no title

No email address available

 

 

 

See also the default variable handling and the blank variable handling pages.

escape

escape is used to encode or escape a variable to html, url, single quotes, hex, hexentity, javascript and mail. By default its html.

 

Parameter Position

Type

Required

Possible Values

Default

Description

1

string

No

html, htmlall, url,

urlpathinfo, quotes, hex, hexentity, javascript,

mail

html

This is the escape format to use.

2

string

No

ISO-8859-1, UTF-8,

and any character set

UTF-8

The character

set encoding passed to

 

 

Parameter Position

Type

Required

Possible Values

Default

Description

 

 

 

h

supported by

tmlentities( [http://php.net/ htmlentities]

 

)

htmlentities() et.

al.

 

Example 5.10. escape

 

 

<?php

 

$smarty->assign('articleTitle',

"'Stiff Opposition Expected to Casketless Funeral Plan'"

);

$smarty->assign('EmailAddress','smarty@example.com');

 

?>

 

 

 

These are example escape template lines followed by the output

 

 

{$articleTitle}

'Stiff Opposition Expected to Casketless Funeral Plan'

 

{$articleTitle|escape}

&#039;Stiff Opposition Expected to Casketless Funeral Plan&#039;

 

{$articleTitle|escape:'html'} {* escapes & " ' < > *} &#039;Stiff Opposition Expected to Casketless Funeral Plan&#039;

 

{$articleTitle|escape:'htmlall'} {* escapes ALL html entities *} &#039;Stiff Opposition Expected to Casketless Funeral Plan&#039;

 

<a href="?title={$articleTitle|escape:'url'}">click here</a>

<a href="?title=%27Stiff%20Opposition%20Expected%20to%20Casketless%20Funeral%20Plan%2

 

{$articleTitle|escape:'quotes'}

\'Stiff Opposition Expected to Casketless Funeral Plan\'

 

<a href="mailto:{$EmailAddress|escape:"hex"}">{$EmailAddress|escape:"hexentity"}</

{$EmailAddress|escape:'mail'} {* this converts to email to text *}

<a href="mailto:%62%6f%..snip..%65%74">&#x62;&#x6f;&#x62..snip..&#x65;&#x74;</a>

 

{'mail@example.com'|escape:'mail'} smarty [AT] example [DOT] com

 

Example 5.11. Other examples

 

 

{* the "rewind" paramater registers the current location *}

<a href="$my_path?page=foo&rewind=$my_uri|urlencode}">click here</a>

 

 

 

This snippet is useful for emails, but see also {mailto}

 

 

 

{* email address mangled *}

<a href="mailto:{$EmailAddress|escape:'hex'}">{$EmailAddress|escape:'mail'}</a>

 

 

 

See also escaping smarty parsing, {mailto} and the obfuscating email addresses page.

 

indent

This indents a string on each line, default is 4. As an optional parameter, you can specify the number of characters to indent. As an optional second parameter, you can specify the character to use to indent with eg use "\t" for a tab.

 

 

Parameter Position

Type

Required

Default

Description

1

integer

No

4

This determines

how many

characters to indent to.

2

string

No

(one space)

This is the character used to indent with.

 

Example 5.12. indent

 

 

<?php

 

$smarty->assign('articleTitle',

'NJ judge to rule on nude beach.

Sun or rain expected today, dark tonight.

Statistics show that teen pregnancy drops off significantly after 25.'

);

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

 

{$articleTitle|indent}

 

{$articleTitle|indent:10}

 

{$articleTitle|indent:1:"\t"}

 

 

 

Will output:

 

 

 

NJ judge to rule on nude beach.

Sun or rain expected today, dark tonight.

Statistics show that teen pregnancy drops off significantly after 25.

 

NJ judge to rule on nude beach.

Sun or rain expected today, dark tonight.

Statistics show that teen pregnancy drops off significantly after 25.

 

NJ judge to rule on nude beach.

Sun or rain expected today, dark tonight.

Statistics show that teen pregnancy drops off significantly after 25.

 

NJ judge to rule on nude beach.

Sun or rain expected today, dark tonight.

Statistics show that teen pregnancy drops off significantly after 25.

 

 

 

See also strip, wordwrap and spacify.

 

lower

This is used to lowercase a variable. This is equivalent to the PHP strtolower() [http://php.net/ strtolower] function.

 

Example 5.13. lower

 

 

<?php

 

$smarty->assign('articleTitle', 'Two Convicts Evade Noose, Jury Hung.');

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|lower}

 

 

 

This will output:

 

 

 

Two Convicts Evade Noose, Jury Hung. two convicts evade noose, jury hung.

 

 

 

See also upper and capitalize.

 

nl2br

All "\n" line breaks will be converted to html <br /> tags in the given variable. This is equivalent to the PHP's nl2br() [http://php.net/nl2br] function.

 

Example 5.14. nl2br

 

 

<?php

 

$smarty->assign('articleTitle',

"Sun or rain expected\ntoday, dark tonight"

);

 

?>

 

 

 

Where the template is:

 

 

 

{$articleTitle|nl2br}

 

 

 

Will output:

 

 

 

Sun or rain expected<br />today, dark tonight

 

 

 

See also word_wrap, count_paragraphs and count_sentences.

regex_replace

A regular expression search and replace on a variable. Use the preg_replace() [http://php.net/ preg_replace] syntax from the PHP manual.

 

Note

Although Smarty supplies this regex convenience modifier, it is usually better to apply regular expressions in PHP, either via custom functions or modifiers. Regular expressions are considered application code and are not part of presentation logic.

 

Parameters

 

Parameter Position

Type

Required

Default

Description

1

string

Yes

n/a

This is the regular expression to be replaced.

2

string

Yes

n/a

This is the string of text to replace with.

 

Example 5.15. regex_replace

 

 

<?php

 

$smarty->assign('articleTitle', "Infertility unlikely to\nbe passed on, experts sa

 

?>

 

 

 

Where template is:

 

 

 

{* replace each carriage return, tab and new line with a space *}

 

{$articleTitle}

{$articleTitle|regex_replace:"/[\r\t\n]/":" "}

 

 

 

Will output:

 

 

 

Infertility unlikely to

be passed on, experts say.

Infertility unlikely to be passed on, experts say.

 

 

 

See also replace and escape.

 

replace

A simple search and replace on a variable. This is equivalent to the PHP's str_replace() [http:// php.net/str_replace] function.

 

 

Parameter Position

Type

Required

Default

Description

1

string

Yes

n/a

This is the string of text to be replaced.

2

string

Yes

n/a

This is the string of text to replace with.

 

Example 5.16. replace

 

 

<?php

 

$smarty->assign('articleTitle', "Child's Stool Great for Use in Garden.");

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|replace:'Garden':'Vineyard'}

{$articleTitle|replace:' ':' '}

 

 

 

Will output:

 

 

 

Child's Stool Great for Use in Garden. Child's Stool Great for Use in Vineyard.

Child's Stool Great for Use in Garden.

 

 

 

See also regex_replace and escape.

 

spacify

spacify is a way to insert a space between every character of a variable. You can optionally pass a different character or string to insert.

 

 

Parameter Position

Type

Required

Default

Description

1

string

No

one space

This what gets inserted between each character of the variable.

 

Example 5.17. spacify

 

 

<?php

 

$smarty->assign('articleTitle', 'Something Went Wrong in Jet Crash, Experts Say.')

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|spacify}

{$articleTitle|spacify:"^^"}

 

 

 

Will output:

 

 

 

Something Went Wrong in Jet Crash, Experts Say.

S o m e t h i n g W .... snip .... s h , E x p e r t s S a y . S^^o^^m^^e^^t^^h^^i^^n^^g^^ .... snip .... ^^e^^r^^t^^s^^ ^^S^^a^^y^^.

 

 

 

See also wordwrap and nl2br.

 

string_format

This is a way to format strings, such as decimal numbers and such. Use the syntax for sprintf() [http:// php.net/sprintf] for the formatting.

 

 

Parameter Position

Type

Required

Default

Description

1

string

Yes

n/a

This is what format to use. (sprintf)

 

Example 5.18. string_format

 

 

<?php

 

$smarty->assign('number', 23.5787446);

 

?>

 

 

 

Where template is:

 

 

 

{$number}

{$number|string_format:"%.2f"}

{$number|string_format:"%d"}

 

 

 

Will output:

 

 

 

23.5787446

23.58

24

 

 

 

 

strip

See also date_format.

 

This replaces all repeated spaces, newlines and tabs with a single space, or with the supplied string.

 

Note

If you want to strip blocks of template text, use the built-in {strip} function.

 

Example 5.19. strip

 

 

<?php

$smarty->assign('articleTitle', "Grandmother of\neight makes\t hole in one.");

$smarty->display('index.tpl');

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|strip}

{$articleTitle|strip:'&nbsp;'}

 

 

 

Will output:

 

 

 

Grandmother of

eight makes hole in one. Grandmother of eight makes hole in one.

Grandmother&nbsp;of&nbsp;eight&nbsp;makes&nbsp;hole&nbsp;in&nbsp;one.

 

 

 

See also {strip} and truncate.

 

strip_tags

This strips out markup tags, basically anything between < and >.

 

 

Parameter Position

Type

Required

Default

Description

1

bool

No

TRUE

This determines whether the tags are replaced by ' ' or ''

 

Example 5.20. strip_tags

 

 

<?php

 

$smarty->assign('articleTitle',

"Blind Woman Gets <font face=\"helvetica\">New Kidney</font> from Dad she Hasn't Seen in <b>years</b>."

);

 

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|strip_tags} {* same as {$articleTitle|strip_tags:true} *}

{$articleTitle|strip_tags:false}

 

 

 

Will output:

 

 

 

Blind Woman Gets <font face="helvetica">New Kidney</font> from Dad she Hasn't Seen Blind Woman Gets New Kidney from Dad she Hasn't Seen in years .

Blind Woman Gets New Kidney from Dad she Hasn't Seen in years.

 

 

 

See also replace and regex_replace.

truncate

This truncates a variable to a character length, the default is 80. As an optional second parameter, you can specify a string of text to display at the end if the variable was truncated. The characters in the string are included with the original truncation length. By default, truncate will attempt to cut off at a word boundary. If you want to cut off at the exact character length, pass the optional third parameter of TRUE.

 

Parameter Position

Type

Required

Default

Description

1

integer

No

80

This determines

how many

characters to truncate to.

2

string

No

...

This is a text string that replaces the truncated text. Its length is included

 

 

Parameter Position

Type

Required

Default

Description

 

 

 

 

in the truncation

length setting.

3

boolean

No

FALSE

This determines whether   or    not to truncate at a word boundary with FALSE, or at the exact character with TRUE.

4

boolean

No

FALSE

This determines whether the truncation happens at   the   end    of the string with FALSE, or in the middle of the string with TRUE. Note that if this setting  is TRUE,  then word boundaries are ignored.

 

Example 5.21. truncate

 

 

 

<?php

$smarty->assign('articleTitle', 'Two Sisters Reunite after Eighteen Years at Check

?>

 

 

 

where template is:

 

 

 

{$articleTitle}

{$articleTitle|truncate}

{$articleTitle|truncate:30}

{$articleTitle|truncate:30:""}

{$articleTitle|truncate:30:"---"}

{$articleTitle|truncate:30:"":true}

{$articleTitle|truncate:30:"...":true}

{$articleTitle|truncate:30:'..':true:true}

 

 

 

This will output:

 

 

 

Two Sisters Reunite after Eighteen Years at Checkout Counter. Two Sisters Reunite after Eighteen Years at Checkout Counter. Two Sisters Reunite after...

Two Sisters Reunite after Two Sisters Reunite after---

Two Sisters Reunite after Eigh Two Sisters Reunite after E... Two Sisters Re..ckout Counter.

 

 

 

upper

This is used to uppercase a variable. This is equivalent to the PHP strtoupper() [http://php.net/ strtoupper] function.

 

Example 5.22. upper

 

 

 

<?php

$smarty->assign('articleTitle', "If Strike isn't Settled Quickly it may Last a Whi

?>

 

 

 

Where template is:

 

 

 

{$articleTitle}

{$articleTitle|upper}

 

 

 

Will output:

 

 

 

If Strike isn't Settled Quickly it may Last a While. IF STRIKE ISN'T SETTLED QUICKLY IT MAY LAST A WHILE.

 

 

 

See also lower and capitalize.

wordwrap

Wraps a string to a column width, the default is 80. As an optional second parameter, you can specify a string of text to wrap the text to the next line, the default is a carriage return "\n". By default, wordwrap will attempt to wrap at a word boundary. If you want to cut off at the exact character length, pass the optional third parameter as TRUE. This is equivalent to the PHP wordwrap() [http://php.net/wordwrap] function.

 

Parameter Position

Type

Required

Default

Description

1

integer

No

80

This determines how many columns to wrap to.

2

string

No

\n

This is the string used to wrap words with.

3

boolean

No

FALSE

This determines whether or not to wrap at a word boundary (FALSE), or at the exact character (TRUE).

 

Example 5.23. wordwrap

 

 

<?php

 

$smarty->assign('articleTitle',

"Blind woman gets new kidney from dad she hasn't seen in years."

);

 

?>

 

 

 

Where template is

 

 

 

{$articleTitle}

 

{$articleTitle|wordwrap:30}

 

{$articleTitle|wordwrap:20}

 

{$articleTitle|wordwrap:30:"<br />\n"}

 

{$articleTitle|wordwrap:26:"\n":true}

 

 

 

Will output:

 

 

 

Blind woman gets new kidney from dad she hasn't seen in years.

 

Blind woman gets new kidney from dad she hasn't seen in years.

 

Blind woman gets new kidney from dad she hasn't seen in years.

 

Blind woman gets new kidney<br /> from dad she hasn't seen in<br /> years.

 

Blind woman gets new kidn ey from dad she hasn't se en in years.

 

See also nl2br and {textformat}.

 

Chapter 6. Combining Modifiers

You can apply any number of modifiers to a variable. They will be applied in the order they are combined, from left to right. They must be separated with a | (pipe) character.

 

Example 6.1. combining modifiers

 

 

<?php

 

$smarty->assign('articleTitle', 'Smokers are Productive, but Death Cuts Efficiency

 

?>

 

 

where template is:

 

 

 

{$articleTitle}

{$articleTitle|upper|spacify}

{$articleTitle|lower|spacify|truncate}

{$articleTitle|lower|truncate:30|spacify}

{$articleTitle|lower|spacify|truncate:30:". . ."}

 

 

 

The above example will output:

 

 

 

Smokers are Productive, but Death Cuts Efficiency.

S M O K E R S A R ....snip.... H C U T S E F F I C I E N C Y .

s m o k e r s a r ....snip.... b u t d e a t h c u t s... s m o k e r s a r e p r o d u c t i v e , b u t . . .

s m o k e r s a r e p. . .

 

Chapter 7. Built-in Functions

Smarty comes with several built-in functions. These built-in functions are the integral part of the smarty template engine. They are compiled into corresponding inline PHP code for maximum performance.

You cannot create your own custom functions with the same name; and you should not need to modify the built-in functions.

A few of these functions have an attribute which collects the result the function to a named template variable instead of being output; much like the {assign} function.

{$var=...}

This is a short-hand version of the {assign} function. You can assign values directly to the template, or assign values to array elements too.

Note

Assignment of variables in-template is essentially placing application logic into the presentation that may be better handled in PHP. Use at your own discretion.

The following attributes can be added to the tag:

Attributes:

 

Attribute Name

Shorthand

Type

Required

Default

Description

scope

n/a

string

No

n/a

The scope of  the assigned variable: 'parent','root' or 'global'

Option Flags:

 

Name

Description

nocache

Assingns the variable with the 'nocache' attribute

Example 7.1. Simple assignment

 

 

{$name='Bob'}

 

The value of $name is {$name}.

 

 

 

The above example will output:

 

 

The value of $name is Bob.

 

Example 7.2. Assignment with math

 

 

{$running_total=$running_total+$some_array[row].some_value}

 

 

 

Example 7.3. Assignment of an array element

 

 

{$user.name="Bob"}

 

 

 

Example 7.4. Assignment of an multidimensional array element

 

 

{$user.name.first="Bob"}

 

 

 

Example 7.5. Appending an array

 

 

{$users[]="Bob"}

 

Example 7.6. Assigment in the scope of calling template

Variables assigned in the included template will be seen in the including template.

 

 

{include file="sub_template.tpl"}

...

{* display variable assigned in sub_template *}

{$foo}<br>

...

 

 

 

The template above includes the example sub_template.tpl below

 

 

...

{* foo will be known also in the including template *}

{$foo="something" scope=parent}

{* bar is assigned only local in the including template *}

{$bar="value"}

...

 

See also {assign} and {append}

{append}

{append} is used for creating or appending template variable arrays during the execution of a template.

Note

Assignment of variables in-template is essentially placing application logic into the presentation that may be better handled in PHP. Use at your own discretion.

Attributes:

 

Attribute Name

Type

Required

Default

Description

var

string

Yes

n/a

The    name    of  the variable being assigned

value

string

Yes

n/a

The value being assigned

index

string

No

n/a

The index for the new array element. If not specified the value is append to the end of the array.

scope

string

No

n/a

The scope of the assigned variable: 'parent','root' or 'global'

 

Option Flags:

 

Name

Description

nocache

Assingns the variable with the 'nocache' attribute

Example 7.7. {append}

 

 

{append var='name' value='Bob' index='first'}

{append var='name' value='Meyer' index='last'}

// or

{append 'name' 'Bob' index='first'} {* short-hand *}

{append 'name' 'Meyer' index='last'} {* short-hand *}

 

The first name is {$name.first}.<br> The last name is {$name.last}.

 

 

The above example will output:

 

 

The first name is Bob. The last name is Meyer.

 

 

See also append() and getTemplateVars().

{assign}

{assign} is used for assigning template variables during the execution of a template.

Note

Assignment of variables in-template is essentially placing application logic into the presentation that may be better handled in PHP. Use at your own discretion.

Note

See also the short-form method of assigning template vars.

Attributes:

 

Attribute Name

Type

Required

Default

Description

var

string

Yes

n/a

The    name    of  the variable being assigned

value

string

Yes

n/a

The value being assigned

scope

string

No

n/a

The scope of the assigned variable:

 

 

Attribute Name

Type

Required

Default

Description

 

 

 

 

'parent','root' or

'global'

 

Option Flags:

 

Name

Description

nocache

Assingns the variable with the 'nocache' attribute

 

Example 7.8. {assign}

 

 

{assign var="name" value="Bob"}

{assign "name" "Bob"} {* short-hand *} The value of $name is {$name}.

 

The above example will output:

 

 

 

The value of $name is Bob.

 

 

 

Example 7.9. {assign} as a nocache variable

 

 

{assign var="name" value="Bob" nocache}

{assign "name" "Bob" nocache} {* short-hand *} The value of $name is {$name}.

 

The above example will output:

 

 

 

The value of $name is Bob.

 

 

 

Example 7.10. {assign} with some maths

 

 

{assign var=running_total value=$running_total+$some_array[$row].some_value}

 

Example 7.11. {assign} in the scope of calling template

 

Variables assigned in the included template will be seen in the including template.

 

 

 

{include file="sub_template.tpl"}

...

{* display variable assigned in sub_template *}

{$foo}<br>

...

 

 

 

The template above includes the example sub_template.tpl below

 

 

...

{* foo will be known also in the including template *}

{assign var="foo" value="something" scope=parent}

{* bar is assigned only local in the including template *}

{assign var="bar" value="value"}

...

 

 

Example 7.12. {assign} a variable to current scope tree

 

You can assign a variable to root of the current root tree. The variable is seen by all templates using the same root tree.

 

 

 

{assign var=foo value="bar" scope="root"}

 

 

 

Example 7.13. {assign} a global variable

 

A glkobal variable is seen by all templates.

 

 

 

{assign var=foo value="bar" scope="global"}

{assign "foo" "bar" scope="global"} {* short-hand *}

 

Example 7.14. Accessing {assign} variables from a PHP script

To access {assign} variables from a php script use getTemplateVars(). Here's the template that creates the variable .

 

 

 

{assign var="foo" value="Smarty"}

 

 

The template variables are only available after/during template execution as in the following script.

 

 

 

<?php

 

// this will output nothing as the template has not been executed echo $smarty->getTemplateVars('foo');

 

// fetch the template to a variable

$whole_page = $smarty->fetch('index.tpl');

 

// this will output 'smarty' as the template has been executed echo $smarty->getTemplateVars('foo');

 

$smarty->assign('foo','Even smarter');

 

// this will output 'Even smarter' echo $smarty->getTemplateVars('foo');

 

?>

 

 

The following functions can also optionally assign template variables.

 

{capture}, {include}, {include_php}, {insert}, {counter}, {cycle}, {eval},

{fetch}, {math}, {textformat}

See also {$var=...}, assign() and getTemplateVars().

{block}

{block} is used to define a named area of template source for template inheritance. For details see section of Template Interitance.

 

The {block} template source area of a child template will replace the correponding areas in the parent template(s).

 

Optionally {block} areas of child and parent templates can be merged into each other. You can append or prepend the parent {block} content by using the append or prepend option flag with the childs

{block} definition. With the {$smarty.block.parent} the {block} content of the parent template can be inserted at any location of the child {block} content. {$smarty.block.child} inserts the {block} content of the child template at any location of the parent {block}.

{blocks}'s can be nested.

 

Attributes:

 

Attribute Name

Type

Required

Default

Description

name

string

Yes

n/a

The    name    of  the template source block

Option Flags (in child templates only):

 

Name

Description

append

The {block} content will be be appended to the content of the parent template {block}

prepend

The {block} content will be prepended to the content of the parent template {block}

nocache

Disables caching of the {block} content

 

Example 7.15. Simple {block} example

parent.tpl

 

 

 

<html>

<head>

<title>{block name="title"}Default Title{/block}</title>

<title>{block "title"}Default Title{/block}</title> {* short-hand *}

</head>

</html>

 

 

 

child.tpl

 

 

 

{extends file="parent.tpl"}

{block name="title"} Page Title

{/block}

 

 

 

The result would look like

 

 

 

<html>

<head>

<title>Page Title</title>

</head>

</html>

 

Example 7.16. Prepend {block} example

parent.tpl

 

 

 

<html>

<head>

<title>{block name="title"}Title - {/block}</title>

</head>

</html>

 

 

 

child.tpl

 

 

 

{extends file="parent.tpl"}

{block name="title" prepend} Page Title

{/block}

 

 

 

The result would look like

 

 

 

<html>

<head>

<title>Title - Page Title</title>

</head>

</html>

 

Example 7.17. Append {block} example

parent.tpl

 

 

 

<html>

<head>

<title>{block name="title"} is my titel{/block}</title>

</head>

</html>

 

 

 

child.tpl

 

 

 

{extends file="parent.tpl"}

{block name="title" append} Page Title

{/block}

 

 

 

The result would look like

 

 

 

<html>

<head>

<title>Page title is my titel</title>

</head>

</html>

 

Example 7.18. {$smarty.block.child} example

parent.tpl

 

 

 

<html>

<head>

<title>{block name="title"}The {$smarty.block.child} was inserted here{/block}

</head>

</html>

 

 

 

child.tpl

 

 

 

{extends file="parent.tpl"}

{block name="title" append} Child Title

{/block}

 

 

 

The result would look like

 

 

 

<html>

<head>

<title>The - Child Title - was inserted here</title>

</head>

</html>

 

Example 7.19. {$smarty.block.parent} example

parent.tpl

 

 

 

<html>

<head>

<title>{block name="title"}Parent Title{/block}</title>

</head>

</html>

 

 

 

child.tpl

 

 

 

{extends file="parent.tpl"}

{block name="title" append}

You will see now - {$smarty.block.parent} - here

{/block}

 

 

 

The result would look like

 

 

 

<html>

<head>

<title>You will see now - Parent Title - here</title>

</head>

</html>

 

 

See    also  Template  interitance, , , and

{extends}

{call}

{call} is used to call a template function defined by the {function} tag just like a plugin function.

Note

Template functions are defined global. Since the Smarty compiler is a single-pass compiler, The

{call} tag must be used to call a template function defined externally from the given template. Otherwise you can directly use the function as {funcname ...} in the template.

The {call} tag must have the attribute which contains the the name of the template function.
 

Values for variables can be passed to the template function as attributes.
 

Attributes:

 

 

Attribute Name

Type

Required

Default

Description

name

string

Yes

n/a

The name of the template function

assign

string

No

n/a

The name of the variable that the output of called template function will be assigned to

[var ...]

[var type]

No

n/a

variable to pass local to template function

 

Option Flags:

 

 

Name

Description

nocache

Cakk the template function in nocache mode

 

Example 7.20. Calling a recursive menu example

 

 

{* define the function *}

{function name=menu level=0}

<ul class="level{$level}">

{foreach $data as $entry}

{if is_array($entry)}

<li>{$entry@key}</li>

{call name=menu data=$entry level=$level+1}

{else}

<li>{$entry}</li>

{/if}

{/foreach}

</ul>

{/function}

 

{* create an array to demonstrate *}

{$menu = ['item1','item2','item3' => ['item3-1','item3-2','item3-3' =>

['item3-3-1','item3-3-2']],'item4']}

 

{* run the array through the function *}

{call name=menu data=$menu}

{call menu data=$menu} {* short-hand *}

 

 

 

Will generate the following output

 

 

item1
item2
item3
item3-1
item3-2
item3-3
+ item3-3-1

+ item3-3-2

item4
 

 

 

See also {function}

{capture}

{capture} is used to collect the output of the template between the tags into a variable instead of displaying it. Any content between {capture name='foo'} and {/capture} is collected into the variable specified in the attribute.

The captured content can be used in the template from the variable where “foo” is the value passed in the attribute. If you do not supply the attribute, then “default” will be used as the name ie .

 

{capture}'s can be nested.

 

Attributes:

 

 

Attribute Name

Type

Required

Default

Description

name

string

Yes

n/a

The name of the captured block

assign

string

No

n/a

The variable name where to assign the captured output to

append

string

No

n/a

The    name     of  an array variable where to append the captured output to

 

Option Flags:

 

 

Name

Description

nocache

Disables caching of this captured block

 

Caution

Be careful when capturing {insert} output. If you have enabled and you have

{insert} commands that you expect to run within cached content, do not capture this content.

 

Example 7.21. {capture} with the name attribute

 

 

{* we don't want to print a div tag unless content is displayed *}

{capture name="banner"}

{capture "banner"} {* short-hand *}

{include file="get_banner.tpl"}

{/capture}

 

{if $smarty.capture.banner ne ""}

<div id="banner">{$smarty.capture.banner}</div>

{/if}

 

Example 7.22. {capture} into a template variable

This example demonstrates the capture function.

 

 

{capture name=some_content assign=popText}

{capture some_content assign=popText} {* short-hand *}

The server is {$my_server_name|upper} at {$my_server_addr}<br> Your ip is {$my_ip}.

{/capture}

<a href="#">{$popText}</a>

 

 

 

Example 7.23. {capture} into a template array variable

This example also demonstrates how multiple calls of capture can be used to create an array with captured content.

 

 

{capture append="foo"}hello{/capture}I say just {capture append="foo"}world{/captu

{foreach $foo as $text}{$text} {/foreach}

 

 

 

The above example will output:

 

 

I say just hello world

 

 

 

See also , {eval}, {fetch}, fetch() and {assign}.

{config_load}

{config_load} is used for loading config from a configuration file into the template.

Attributes:

 

Attribute Name

Type

Required

Default

Description

file

string

Yes

n/a

The name of the config file to include

section

string

No

n/a

The name of the section to load

scope

string

no

local

How the scope of the loaded variables are treated, which must     be      one of   local,   parent or global. local

 

 

Attribute Name

Type

Required

Default

Description

 

 

 

 

means variables

are  loaded   into the local template context. parent means variables are loaded into both the local context and the parent template that called it. global means variables are available to all templates.

 

Example 7.24. {config_load}

 

The example.conf file.

 

#this is config file comment # global variables

pageTitle = "Main Menu" bodyBgColor = #000000

tableBgColor = #000000 rowBgColor = #00ff00

 

#customer variables section [Customer]

pageTitle = "Customer Info"

 

 

 

and the template

 

 

 

{config_load file="example.conf"}

{config_load "example.conf"} {* short-hand *}

 

<html>

<title>{#pageTitle#|default:"No title"}</title>

<body bgcolor="{#bodyBgColor#}">

<table border="{#tableBorderSize#}" bgcolor="{#tableBgColor#}">

<tr bgcolor="{#rowBgColor#}">

<td>First</td>

<td>Last</td>

<td>Address</td>

</tr>

</table>

</body>

</html>

 

 

 

Config Files may also contain sections. You can load variables from within a section with the added attribute . Note that global config variables are always loaded along with section variables, and same-named section variables overwrite the globals.

 

Note

Config file sections and the built-in template function called {section} have nothing to do with each other, they just happen to share a common naming convention.

 

Example 7.25. function {config_load} with section

 

 

{config_load file='example.conf' section='Customer'}

{config_load 'example.conf' 'Customer'} {* short-hand *}

 

<html>

<title>{#pageTitle#}</title>

<body bgcolor="{#bodyBgColor#}">

<table border="{#tableBorderSize#}" bgcolor="{#tableBgColor#}">

<tr bgcolor="{#rowBgColor#}">

<td>First</td>

<td>Last</td>

<td>Address</td>

</tr>

</table>

</body>

</html>

 

 

 

See to create arrays of config file variables.

 

See also the config files page, config variables page, , get_config_vars() and

config_load().

 

{debug}

{debug} dumps the debug console to the page. This works regardless of the debug settings in the php script. Since this gets executed at runtime, this is only able to show the assigned variables; not the templates that are in use. However, you can see all the currently available variables within the scope of a template.

 

If caching is enabled and a page is loaded from cache {debug} does show only the variables which assigned for the cached page.

 

See also the debugging console page.

 

{extends}

{extends} tags are used in child templates in template inheritance for extending parent templates. For details see section of Template Interitance.

 

The {extends} tag must be on the first line of the template.
 

If a child template extends a parent template with the {extends} tag it may contain only {block}
tags. Any other template content is ignored.

 

Use the syntax for template resources to extend files outside of the directory.
 

Attributes:

 

 

Attribute Name

Type

Required

Default

Description

file

string

Yes

n/a

The name of the template file which is extended

 

Example 7.26. Simple {extends} example

 

 

{extends file='parent.tpl'}

{extends 'parent.tpl'} {* short-hand *}

 

 

 

 

{for}

See also Template Interitance and {block}.

 

The {for}{forelse} tag is used to create simple loops. The following different formarts are supported:

 

{for $var=$start to $end} simple loop with step size of 1.
 

{for $var=$start to $end step $step} loop with individual step size.
 

{forelse} is executed when the loop is not iterated.

 

Attributes:

 

 

Attribute Name

Shorthand

Type

Required

Default

Description

max

n/a

integer

No

n/a

Limit the

number of iterations

 

Option Flags:

 

 

Name

Description

nocache

Disables caching of the {for} loop

 

Example 7.27. A simple {for} loop

 

 

<ul>

{for $foo=1 to 3}

<li>{$foo}</li>

{/for}

</ul>

 

 

 

The above example will output:

 

 

 

<ul>

<li>1</li>

<li>2</li>

<li>3</li>

</ul>

 

 

 

Example 7.28. Using the max attribute

 

 

$smarty->assign('to',10);

 

 

 

 

 

<ul>

{for $foo=3 to $to max=3}

<li>{$foo}</li>

{/for}

</ul>

 

 

 

The above example will output:

 

 

 

<ul>

<li>3</li>

<li>4</li>

<li>5</li>

</ul>

 

Example 7.29. Excution of {forelse}

 

 

$smarty->assign('start',10);

$smarty->assign('to',5);

 

 

 

 

 

<ul>

{for $foo=$start to $to}

<li>{$foo}</li>

{forelse}

no iteration

{/for}

</ul>

 

 

 

The above example will output:

 

 

 

no iteration

 

 

 

See also {foreach} and {section}

{foreach},{foreachelse}

{foreach} is used for looping over arrays of data. {foreach} has a simpler and cleaner syntax than the {section} loop, and can also loop over associative arrays.

 

{foreach $arrayvar as $itemvar}

 

{foreach $arrayvar as $keyvar=>$itemvar}

 

Note

This foreach syntax does not accept any named attributes. This syntax is new to Smarty 3, however the Smarty 2.x syntax {foreach from=$myarray key="mykey" item="myitem"} is still supported.

 

{foreach} loops can be nested.
 

The variable, usually an array of values, determines the number of times {foreach} will loop. You can also pass an integer for arbitrary loops.
 

{foreachelse} is executed when there are no values in the variable.
 

{foreach} properties are , , , , , .
 

Instead   of specifying the variable you can access the current key of the loop item by (see examples below).
 

Note

The  $var@property syntax  is  new  to  Smarty  3,  however  when  using  the  Smarty  2

{foreach from=$myarray key="mykey" item="myitem"} style  syntax, the

$smarty.foreach.name.property syntax is still supported.

Note

Although you can retrieve the array key with the syntax {foreach $myArray as $myKey

=> $myValue}, the key is always available as $myValue@key within the foreach loop.

 

Option Flags:

 

Name

Description

nocache

Disables caching of the {foreach} loop

 

Example 7.30. A simple {foreach} loop

 

 

<?php

$arr = array('red', 'green', 'blue');

$smarty->assign('myColors', $arr);

?>

 

 

 

Template to output in an un-ordered list

 

 

 

<ul>

{foreach $myColors as $color}

<li>{$color}</li>

{/foreach}

</ul>

 

 

 

The above example will output:

 

 

 

<ul>

<li>red</li>

<li>green</li>

<li>blue</li>

</ul>

 

Example 7.31. Demonstrates the an additional key variable

 

 

 

<?php

$people = array('fname' => 'John', 'lname' => 'Doe', 'email' => 'j.doe@example.com

$smarty->assign('myPeople', $people);

?>

 

 

 

Template to output as key/value pairs.

 

 

 

<ul>

{foreach $myPeople as $value}

<li>{$value@key}: {$value}</li>

{/foreach}

</ul>

 

 

 

The above example will output:

 

 

 

<ul>

<li>fname: John</li>

<li>lname: Doe</li>

<li>email: j.doe@example.com</li>

</ul>

 

Example 7.32. {foreach} with nested item and key

Assign an array to Smarty, the key contains the key for each looped value.

 

 

 

<?php

$smarty->assign('contacts', array(

array('phone' => '555-555-1234',

'fax' => '555-555-5678',

'cell' => '555-555-0357'),

array('phone' => '800-555-4444',

'fax' => '800-555-3333',

'cell' => '800-555-2222')

));

?>

 

 

 

The template to output .

 

 

 

{* key always available as a property *}

{foreach $contacts as $contact}

{foreach $contact as $value}

{$value@key}: {$value}

{/foreach}

{/foreach}

 

{* accessing key the PHP syntax alternate *}

{foreach $contacts as $contact}

{foreach $contact as $key => $value}

{$key}: {$value}

{/foreach}

{/foreach}

 

 

 

Either of the above examples will output:

 

 

 

phone: 555-555-1234

fax: 555-555-5678

cell: 555-555-0357

phone: 800-555-4444

fax: 800-555-3333

cell: 800-555-2222

 

Example 7.33. Database example with {foreachelse}

A database (PDO) example of looping over search results. This example is looping over a PHP iterator instead of an array().

 

 

<?php

include('Smarty.class.php');

 

$smarty = new Smarty;

 

$dsn = 'mysql:host=localhost;dbname=test';

$login = 'test';

$passwd = 'test';

 

// setting PDO to use buffered queries in mysql is

// important if you plan on using multiple result cursors

// in the template.

 

$db = new PDO($dsn, $login, $passwd, array( PDO::MYSQL_ATTR_USE_BUFFERED_QUERY => true));

 

$res = $db->prepare("select * from users");

$res->execute();

$res->setFetchMode(PDO::FETCH_LAZY);

 

// assign to smarty

$smarty->assign('res',$res);

 

$smarty->display('index.tpl');?>

?>

 

 

 

 

 

{foreach $res as $r}

{$r.id}

{$r.name}

{foreachelse}

.. no results ..

{/foreach}

 

 

 

The above is assuming the results contain the columns named id and name.

What is the advantage of an iterator vs. looping over a plain old array? With an array, all the results are accumulated into memory before being looped. With an iterator, each result is loaded/released within the loop. This saves processing time and memory, especially for very large result sets.

@index

 

contains the current array index, starting with zero.

 

Example 7.34. index example

 

 

{* output empty row on the 4th iteration (when index is 3) *}

<table>

{foreach $items as $i}

{if $i@index eq 3}

{* put empty table row *}

<tr><td>nbsp;</td></tr>

{/if}

<tr><td>{$i.label}</td></tr>

{/foreach}

</table>

 

 

 

@iteration

contains the current loop iteration and always starts at one, unlike . It is incremented by one on each iteration.

 

Example 7.35. iteration example: is div by

The "is div by" operator can be used to detect a specific iteration. Here we bold-face the name every 4th iteration.

 

 

 

{foreach $myNames as $name}

{if $name@iteration is div by 4}

<b>{$name}</b>

{/if}

{$name}

{/foreach}

 

Example 7.36. iteration example: is even/odd by

The "is even by" and "is odd by" operators can be used to alternate something every so many iterations. Choosing between even or odd rotates which one starts. Here we switch the font color every 3rd iteration.

 

 

 

{foreach $myNames as $name}

{if $name@iteration is even by 3}

<span style="color: #000">{$name}</span>

{else}

<span style="color: #eee">{$name}</span>

{/if}

{/foreach}

 

 

 

This will output something similar to this:

 

 

 

<span style="color: #000">...</span>

<span style="color: #000">...</span>

<span style="color: #000">...</span>

<span style="color: #eee">...</span>

<span style="color: #eee">...</span>

<span style="color: #eee">...</span>

<span style="color: #000">...</span>

<span style="color: #000">...</span>

<span style="color: #000">...</span>

<span style="color: #eee">...</span>

<span style="color: #eee">...</span>

<span style="color: #eee">...</span>

...

 

 

 

@first

is TRUE if the current {foreach} iteration is the initial one. Here we display a table header row on the first iteration.

 

Example 7.37. first property example

 

 

{* show table header at first iteration *}

<table>

{foreach $items as $i}

{if $i@first}

<tr>

<th>key</td>

<th>name</td>

</tr>

{/if}

<tr>

<td>{$i@key}</td>

<td>{$i.name}</td>

</tr>

{/foreach}

</table>

 

 

 

@last

 

is set to TRUE if the current {foreach} iteration is the final one. Here we display a horizontal rule on the last iteration.

 

Example 7.38. last property example

 

 

{* Add horizontal rule at end of list *}

{foreach $items as $item}

<a href="#{$item.id}">{$item.name}</a>{if $prod@last}<hr>{else},{/if}

{foreachelse}

... no items to loop ...

{/foreach}

 

 

 

@show

The show property can be used after the execution of a {foreach} loop to detect if data has been displayed or not. is a boolean value.

 

Example 7.39. show property example

 

 

<ul>

{foreach $myArray as $name}

<li>{$name}</li>

{/foreach}

</ul>

{if $name@show} do something here if the array contained data {/if}

 

@total

 

 

 

contains the number of iterations that this {foreach} will loop. This can be used inside or after

the {foreach}.

Example 7.40. total property example

 

 

{* show number of rows at end *}

{foreach $items as $item}

{$item.name}<hr/>

{if $prod@last}

<div id="total">{$prod@total} items</div>

{/if}

{foreachelse}

... no items to loop ...

{/foreach}

 

See also {section} and {for}.

{function}

{function} is used to create functions within a template and call them just like a plugin function. Instead of writing a plugin that generates presentational content, keeping it in the template is often a more manageable choice. It also simplifies data traversal, such as deeply nested menus.

Note

Template functions are defined global. Since the Smarty compiler is a single-pass compiler, The

{call} tag must be used to call a template function defined externally from the given template. Otherwise you can directly use the function as {funcname ...} in the template.

The {function} tag must have the attribute which contains the the name of the template function. A tag with this name can be used to call the template function.
Default values for variables can be passed to the template function as attributes. The default values can be overwritten when the template function is being called..
You can use all variables from the calling template inside the template function. Changes to variables or new created variables inside the template function have local scope and are not visible inside the calling template after the template function is executed.
 

Attributes:

 

Attribute Name

Type

Required

Default

Description

name

string

Yes

n/a

The name of the template function

[var ...]

[var type]

No

n/a

default variable value to pass local to the template function

 

Example 7.41. Recursive menu {function} example

 

 

{* define the function *}

{function name=menu level=0}

{function menu level=0} {* short-hand *}

<ul class="level{$level}">

{foreach $data as $entry}

{if is_array($entry)}

<li>{$entry@key}</li>

{menu data=$entry level=$level+1}

{else}

<li>{$entry}</li>

{/if}

{/foreach}

</ul>

{/function}

 

{* create an array to demonstrate *}

{$menu = ['item1','item2','item3' => ['item3-1','item3-2','item3-3' =>

['item3-3-1','item3-3-2']],'item4']}

 

{* run the array through the function *}

{menu data=$menu}

 

 

 

Will generate the following output

 

 

 

item1
item2
item3
item3-1
item3-2
item3-3
+ item3-3-1

+ item3-3-2

item4
 

See also {call}

 

{if},{elseif},{else}

{if} statements in Smarty have much the same flexibility as PHP if [http://php.net/if] statements, with a few added features for the template engine. Every {if} must be paired with a matching {/if}. {else} and {elseif} are also permitted. All PHP conditionals and functions are recognized, such as ||, or, &&, and, is_array(), etc.

 

If securty is enabled, only PHP functions from property of the securty policy are allowed. See the Security section for details.

 

The following is a list of recognized qualifiers, which must be separated from surrounding elements by spaces. Note that items listed in [brackets] are optional. PHP equivalents are shown where applicable.

 

 

Qualifier

Alternates

Syntax Example

Meaning

PHP Equivalent

==

eq

$a eq $b

equals

==

!=

ne, neq

$a neq $b

not equals

!=

>

gt

$a gt $b

greater than

>

<

lt

$a lt $b

less than

<

>=

gte, ge

$a ge $b

greater than or equal

>=

<=

lte, le

$a le $b

less than or equal

<=

===

 

$a === 0

check for identity

===

!

not

not $a

negation (unary)

!

%

mod

$a mod $b

modulous

%

is [not] div by

 

$a is not div by 4

divisible by

$a % $b == 0

is [not] even

 

$a is not even

[not] an even number (unary)

$a % 2 == 0

is [not] even by

 

$a is not even by $b

grouping level [not] even

($a / $b) % 2 == 0

is [not] odd

 

$a is not odd

[not] an odd number (unary)

$a % 2 != 0

is [not] odd by

 

$a is not odd by $b

[not] an odd grouping

($a / $b) % 2 != 0

{* same as above *}

{if $name == 'Fred' || $name == 'Wilma'}

...

{/if} Built-in Functions

 

{E*xapmaprelent7h.4e2s.i{sif}asrteateamlleonwtesd *}

{if ( $amount < 0 or $amount > 1000 ) and $volume >= #minVolAmt#}

...

{/if}

 

 

{* you can also embed php function calls *}

{if count($var) gt 0}

...

{/if}

 

{* check for array. *}

{if is_array($foo) }

.....

{/if}

 

{* check for not null. *}

{if isset($foo) }

.....

{/if}

 

 

{* test if values are even or odd *}

{if $var is even}

...

{/if}

{if $var is odd}

...

{/if}

{if $var is not odd}

...

{/if}

 

 

{* test if var is divisible by 4 *}

{if $var is div by 4}

...

{/if}

 

 

{*

test if var is even, grouped by two. i.e.,

0=even, 1=even, 2=odd, 3=odd, 4=even, 5=even, etc.

*}

{if $var is even by 2}

...

{/if}

 

{* 0=even, 1=even, 2=even, 3=odd, 4=odd, 5=odd, etc. *}

{if $var is even by 3}

...

{/if}

 

Example 7.43. {if} with more examples

 

 

{if isset($name) && $name == 'Blog'}

{* do something *}

{elseif $name == $foo}

{* do something *}

{/if}

 

{if is_array($foo) && count($foo) > 0}

{* do a foreach loop *}

{/if}

 

 

{include}

{include} tags are used for including other templates in the current template. Any variables available in the current template are also available within the included template.

 

The {include} tag must have the attribute which contains the template resource path.
 

Setting the optional attribute specifies the template variable that the output of {include} is assigned to, instead of being displayed. Similar to {assign}.
Variables can be passed to included templates as attributes. Any variables explicitly passed to an included template are only available within the scope of the included file. Attribute variables override current template variables, in the case when they are named the same.
 

You can use all variables from the including template inside the included template. But changes to variables or new created variables inside the included template have local scope and are not visible inside the including template after the {include} statement. This default behaviour can be changed for all variables assigned in the included template by using the scope attribute at the {include} statement or for individual variables by using the scope attribute at the {assign} statement. The later is usefull to return values from the inculded template to the includung template.
 

Use the syntax for template resources to {include} files outside of the directory.
 

Attributes:

 

Attribute Name

Type

Required

Default

Description

file

string

Yes

n/a

The name of the template file to include

assign

string

No

n/a

The name of the variable that the output of include will be assigned to

cache_lifetime

integer

No

n/a

Enable caching of this subtemplate with an individual cache lifetime

 

 

Attribute Name

Type

Required

Default

Description

compile_id

string/integer

No

n/a

Compile this subtemplate  with an individual compile_id

cache_id

string/integer

No

n/a

Enable caching of this subtemplate with an individual cache_id

scope

string

No

n/a

Define the  scope  of all in

the subtemplate assigned variables: 'parent','root' or 'global'

[var ...]

[var type]

No

n/a

variable to pass local to template

 

Option Flags:

 

 

Name

Description

nocache

Disables caching of this subtemplate

caching

Enable caching of this subtemplate

inline

If set merge the compile code of the subtemplate into the compiled calling template

 

Example 7.44. Simple {include} example

 

 

<html>

<head>

<title>{$title}</title>

</head>

<body>

{include file='page_header.tpl'}

 

{* body of template goes here, the $tpl_name variable is replaced with a value eg 'contact.tpl'

*}

{include file="$tpl_name.tpl"}

 

{* using shortform file attribute *}

{include 'page_footer.tpl'}

</body>

</html>

 

Example 7.45. {include} passing variables

 

 

{include 'links.tpl' title='Newest links' links=$link_array}

{* body of template goes here *}

{include 'footer.tpl' foo='bar'}

 

 

 

The template above includes the example links.tpl below

 

 

<div id="box">

<h3>{$title}{/h3>

<ul>

{foreach from=$links item=l}

.. do stuff ...

</foreach}

</ul>

</div>

 

 

Example 7.46. {include} using parent scope

 

Variables assigned in the included template will be seen in the including template.

 

 

 

{include 'sub_template.tpl' scope=parent}

...

{* display variables assigned in sub_template *}

{$foo}<br>

{$bar}<br>

...

 

 

 

The template above includes the example sub_template.tpl below

 

 

...

{assign var=foo value='something'}

{assign var=bar value='value'}

...

 

Example 7.47. {include} with disabled caching

 

The included template will not be cached.

 

 

 

{include 'sub_template.tpl' nocache}

...

 

 

 

Example 7.48. {include} with individual cache lifetime

 

In this example included template will be cached with an individual cache lifetime of 500 seconds.

 

 

 

{include 'sub_template.tpl' cache_lifteime=500}

...

 

 

 

Example 7.49. {include} with forced caching

 

In this example included template will be cached independent of the global cahing setting.

 

 

 

{include 'sub_template.tpl' caching}

...

 

 

 

Example 7.50. {include} and assign to variable

 

This example assigns the contents of nav.tpl to the $navbar variable, which is then output at both the top and bottom of the page.

 

 

 

<body>

{include 'nav.tpl' assign=navbar}

{include 'header.tpl' title='Smarty is cool'}

{$navbar}

{* body of template goes here *}

{$navbar}

{include 'footer.tpl'}

</body>

 

Example 7.51. Various {include} resource examples

 

 

{* absolute filepath *}

{include file='/usr/local/include/templates/header.tpl'}

 

{* absolute filepath (same thing) *}

{include file='file:/usr/local/include/templates/header.tpl'}

 

{* windows absolute filepath (MUST use "file:" prefix) *}

{include file='file:C:/www/pub/templates/header.tpl'}

 

{* include from template resource named "db" *}

{include file='db:header.tpl'}

 

{* include a $variable template - eg $module = 'contacts' *}

{include file="$module.tpl"}

 

{* wont work as its single quotes ie no variable substitution *}

{include file='$module.tpl'}

 

{* include a multi $variable template - eg amber/links.view.tpl *}

{include file="$style_dir/$module.$view.tpl"}

 

 

 

See also {include_php}, {insert}, {php}, template resources and componentized templates.

{include_php}

IMPORTANT NOTICE

{include_php} is deprecated from Smarty, use registered plugins to properly insulate presentation from the application code.

 

Attribute Name

Type

Required

Default

Description

file

string

Yes

n/a

The name of the php file to include as absolute path

once

boolean

No

 

whether or not to include the  php  file more than once if included multiple times

assign

string

No

n/a

The    name    of  the variable  that the output of include_php will be assigned to

Option Flags:

 

 

Name

Description

nocache

Disables caching of inluded PHP script

{include_php} tags are used to include a php script in your template. The path of the attribute

can  be  either absolute, or relative to . If security is enabled, then the script must be located in the path of the securty policy. See the Security section for details.

By default, php files are only included once even if called multiple times in the template. You can specify that it should be included every time with the attribute. Setting once to FALSE will include the php script each time it is included in the template.

You can optionally pass the attribute, which will specify a template variable name that the output of {include_php} will be assigned to instead of displayed.

The smarty object is available as within the PHP script that you include.

 

Example 7.52. function {include_php}

The load_nav.php file:

 

 

<?php

 

// load in variables from a mysql db and assign them to the template require_once('database.class.php');

$db = new Db();

$db->query('select url, name from navigation order by name');

$this->assign('navigation', $db->getRows());

 

?>

 

 

 

where the template is:

 

 

{* absolute path, or relative to $trusted_dir *}

{include_php file='/path/to/load_nav.php'}

{include_php '/path/to/load_nav.php'} {* short-hand *}

 

{foreach item='nav' from=$navigation}

<a href="{$nav.url}">{$nav.name}</a><br />

{/foreach}

 

 

 

See also {include}, , {php}, {capture}, template resources and componentized templates

{insert}

{insert} tags work much like {include} tags, except that {insert} tags are NOT cached when template caching is enabled. They will be executed on every invocation of the template.

 

 

Attribute Name

Type

Required

Default

Description

name

string

Yes

n/a

The    name    of  the insert function (insert_   )   or insert plugin

assign

string

No

n/a

The name of the template variable the output will be assigned to

script

string

No

n/a

The name of the php script that is included before the insert function is called

[var ...]

[var type]

No

n/a

variable to pass to insert function

Let's say you have a template with a banner slot at the top of the page. The banner can contain any mixture of HTML, images, flash, etc. so we can't just use a static link here, and we don't want this contents cached with the page. In comes the {insert} tag: the template knows #banner_location_id# and #site_id# values (gathered from a config file), and needs to call a function to get the banner contents.

 

Example 7.53. function {insert}

 

{* example of fetching a banner *}

{insert name="getBanner" lid=#banner_location_id# sid=#site_id#}

{insert "getBanner" lid=#banner_location_id# sid=#site_id#} {* short-hand *}

In this example, we are using the name “getBanner” and passing the parameters #banner_location_id# and #site_id#. Smarty will look for a function named insert_getBanner() in your PHP application, passing the values of #banner_location_id# and #site_id# as the first argument in an associative array. All {insert} function names in your application must be prepended with "insert_" to remedy possible function name- space conflicts. Your insert_getBanner() function should do something with the passed values and return the results. These results are then displayed in the template in place of the {insert} tag. In this example, Smarty would call this function: insert_getBanner(array("lid" => "12345","sid" => "67890")); and display the returned results in place of the {insert} tag.

If you supply the attribute, the output of the {insert} tag will be assigned to this template variable instead of being output to the template.
Note

Assigning the output to a template variable isn't too useful with caching enabled.

If you supply the attribute, this php script will be included (only once) before the {insert} function is executed. This is the case where the insert function may not exist yet, and a php script must be included first to make it work.
The path can be either absolute, or relative to . If security is enabled, then the script must be located in the path of the securty policy. See the Security section for details.

The Smarty object is passed as the second argument. This way you can reference and modify information in the Smarty object from within the {insert} function.

 

If no PHP script can be found Smarty is looking for a corresponding insert plugin.

 

Technical Note

It is possible to have portions of the template not cached. If you have caching turned on,

{insert} tags will not be cached. They will run dynamically every time the page is created, even within cached pages. This works good for things like banners, polls, live weather, search results, user feedback areas, etc.

 

See also {include}

 

{ldelim},{rdelim}

{ldelim} and {rdelim} are used for escaping template delimiters, by default { and }. You can also use {literal}{/literal} to escape blocks of text eg Javascript or CSS. See also the complimentary

.

 

Example 7.54. {ldelim}, {rdelim}

 

 

{* this will print literal delimiters out of the template *}

 

{ldelim}funcname{rdelim} is how functions look in Smarty!

 

 

 

The above example will output:

 

 

 

{funcname} is how functions look in Smarty!

 

 

 

Another example with some Javascript

 

 

 

<script language="JavaScript"> function foo() {ldelim}

... code ...

{rdelim}

</script>

 

 

 

will output

 

 

 

<script language="JavaScript"> function foo() {

.... code ...

}

</script>

 

 

 

Example 7.55. Another Javascript example

 

 

 

<script language="JavaScript" type="text/javascript"> function myJsFunction(){ldelim}

alert("The server name\n{$smarty.server.SERVER_NAME}\n{$smarty.server.SERV

{rdelim}

</script>

<a href="javascript:myJsFunction()">Click here for Server Info</a>

 

 

See also {literal} and escaping Smarty parsing.

 

{literal}

{literal} tags allow a block of data to be taken literally. This is typically used around Javascript   or stylesheet blocks where {curly braces} would interfere with the template delimiter syntax. Anything within {literal}{/literal} tags is not interpreted, but displayed as-is. If you need template  tags embedded in a {literal} block, consider using {ldelim}{rdelim} to escape the individual delimiters instead.

 

Note

{literal}{/literal} tags are normally not necessary, as Smarty ignores delimiters that are surrounded by whitespace. Be sure your javascript and CSS curly braces are surrounded by whitespace. This is new behavior to Smarty 3.

 

Example 7.56. {literal} tags

 

 

<script>

// the following braces are ignored by Smarty

// since they are surrounded by whitespace function myFoo {

alert('Foo!');

}

// this one will need literal escapement

{literal}

function myBar {alert('Bar!');}

{/literal}

</script>

 

 

 

See also {ldelim} {rdelim} and the escaping Smarty parsing page.

 

{nocache}

{nocache} is used to disable caching of a template section. Every {nocache} must be paired with a matching {/nocache}.

 

Note

Be sure any variables used within a non-cached section are also assigned from PHP when the page is loaded from the cache.

 

Example 7.57. Preventing a template section from being cached

 

 

 

Today's date is

{nocache}

{$smarty.now|date_format}

{/nocache}

 

 

 

The above code will output the current date on a cached page. See also the caching section.

{php}

 

IMPORTANT NOTICE

{php} tags are deprecated from Smarty, and should not be used. Put your PHP logic in PHP scripts or plugin functions instead.

The {php} tags allow PHP code to be embedded directly into the template. They will not be escaped, regardless of the setting.

 

Example 7.58. php code within {php} tags

 

 

{php}

// including a php script directly from the template. include('/path/to/display_weather.php');

{/php}

 

 

 

Example 7.59. {php} tags with global and assigning a variable

 

 

{* this template includes a {php} block that assign's the variable $varX *}

{php}

global $foo, $bar; if($foo == $bar){

echo 'This will be sent to browser';

}

// assign a variable to Smarty

$this->assign('varX','Toffee');

{/php}

{* output the variable *}

<strong>{$varX}</strong> is my fav ice cream :-)

 

 

See also , {include_php}, {include}, {insert} and componentized templates.

 

{section},{sectionelse}

A {section} is for looping over sequentially indexed arrays of data, unlike {foreach} which is used to loop over a single associative array. Every {section} tag must be paired with a closing {/ section} tag.

 

Note

The {foreach} loop can do everything a {section} loop can do, and has a simpler and easier syntax. It is usually preferred over the {section} loop.

 

Note

{section} loops cannot loop over associative arrays, they must be numerically indexed, and sequential (0,1,2,...). For associative arrays, use the {foreach} loop.

 

 

Attribute Name

Type

Required

Default

Description

name

string

Yes

n/a

The name of the section

loop

mixed

Yes

n/a

Value to determine the number of loop iterations

start

integer

No

0

The index position that the section will begin looping. If the value is negative, the  start  position  is calculated from the end of the  array. For example, if there are seven values in the loop array   and   start is

-2, the start  index is 5. Invalid values (values outside of the    length    of  the  loop   array) are automatically truncated to the closest valid value.

step

integer

No

1

The step value that will be used to traverse the loop array. For example, step=2  will  loop on index 0,2,4,

 

 

Attribute Name

Type

Required

Default

Description

 

 

 

 

etc. If step is

negative, it will step through the array backwards.

max

integer

No

n/a

Sets the maximum number of times the section will loop.

show

boolean

No

 

Determines whether or not to show this section

 

Option Flags:

 

 

Name

Description

nocache

Disables caching of the {section} loop

 

Required attributes are and .
 

The of the {section} can be anything you like, made up of letters, numbers and underscores, like PHP variables [http://php.net/language.variables].
 

{section}'s can be nested, and the nested {section} names must be unique from each other.
 

The attribute, usually an array of values, determines the number of times the {section} will loop. You can also pass an integer as the loop value.
 

When printing a variable within a {section}, the {section} must be given next to variable name within [brackets].
 

{sectionelse} is executed when there are no values in the loop variable.
 

A {section} also has its own variables that handle {section} properties. These properties are accessible as: where “name” is the attribute .
 

{section} properties are , , , , , ,
, , , .

 

Example 7.60. Looping a simple array with {section}

 

assign() an array to Smarty

 

 

<?php

$data = array(1000,1001,1002);

$smarty->assign('custid',$data);

?>

 

 

The template that outputs the array

 

 

 

{* this example will print out all the values of the $custid array *}

{section name=customer loop=$custid}

{section customer $custid} {* short-hand *} id: {$custid[customer]}<br />

{/section}

<hr />

{* print out all the values of the $custid array reversed *}

{section name=foo loop=$custid step=-1}

{section foo $custid step=-1} {* short-hand *}

{$custid[foo]}<br />

{/section}

 

 

 

The above example will output:

 

 

 

id: 1000<br /> id: 1001<br /> id: 1002<br />

<hr />

id: 1002<br /> id: 1001<br /> id: 1000<br />

 

Example 7.61. {section} without an assigned array

 

 

{section name=foo start=10 loop=20 step=2}

{$smarty.section.foo.index}

{/section}

<hr />

{section name=bar loop=21 max=6 step=-2}

{$smarty.section.bar.index}

{/section}

 

 

The above example will output:

 

 

 

10 12 14 16 18

<hr />

20 18 16 14 12 10

 

 

 

Example 7.62. Naming a {section}

 

The of the {section} can be anything you like, see PHP variables [http://php.net/ language.variables]. It is used to reference the data within the {section}.

 

 

{section name=anything loop=$myArray}

{$myArray[anything].foo}

{$name[anything]}

{$address[anything].bar}

{/section}

 

Example 7.63. Looping an associative array with {section}

This is an example of printing an associative array of data with a {section}. Following is the php script to assign the array to Smarty.

 

 

<?php

$data = array(

array('name' => 'John Smith', 'home' => '555-555-5555',

'cell' => '666-555-5555', 'email' => 'john@myexample.com'), array('name' => 'Jack Jones', 'home' => '777-555-5555',

'cell' => '888-555-5555', 'email' => 'jack@myexample.com'), array('name' => 'Jane Munson', 'home' => '000-555-5555',

'cell' => '123456', 'email' => 'jane@myexample.com')

);

$smarty->assign('contacts',$data);

?>

 

 

The template to output

 

 

{section name=customer loop=$contacts}

<p>

name: {$contacts[customer].name}<br /> home: {$contacts[customer].home}<br /> cell: {$contacts[customer].cell}<br /> e-mail: {$contacts[customer].email}

</p>

{/section}

 

 

The above example will output:

 

 

<p>

name: John Smith<br /> home: 555-555-5555<br /> cell: 666-555-5555<br />

e-mail: john@myexample.com

</p>

<p>

name: Jack Jones<br />

home phone: 777-555-5555<br /> cell phone: 888-555-5555<br /> e-mail: jack@myexample.com

</p>

<p>

name: Jane Munson<br />

home phone: 000-555-5555<br /> cell phone: 123456<br />

e-mail: jane@myexample.com

</p>

 

Example 7.64. {section} demonstrating the loop variable

This example assumes that , and are all arrays containing the same number of values. First the php script that assign's the arrays to Smarty.

 

 

<?php

 

$id = array(1001,1002,1003);

$smarty->assign('custid',$id);

 

$fullnames = array('John Smith','Jack Jones','Jane Munson');

$smarty->assign('name',$fullnames);

 

$addr = array('253 Abbey road', '417 Mulberry ln', '5605 apple st');

$smarty->assign('address',$addr);

 

?>

 

The variable only determines the number of times to loop. You can access ANY variable from the template within the {section}. This is useful for looping multiple arrays. You can pass an array which will determine the loop count by the array size, or you can pass an integer to specify the number of loops.

 

 

{section name=customer loop=$custid}

<p>

id: {$custid[customer]}<br /> name: {$name[customer]}<br /> address: {$address[customer]}

</p>

{/section}

 

 

The above example will output:

 

 

<p>

id: 1000<br />

name: John Smith<br /> address: 253 Abbey road

</p>

<p>

id: 1001<br />

name: Jack Jones<br /> address: 417 Mulberry ln

</p>

<p>

id: 1002<br />

name: Jane Munson<br /> address: 5605 apple st

</p>

 

 

{section}'s can be nested as deep as you like. With nested {section}'s, you can access complex data structures, such as multi-dimensional arrays. This is an example .php script thats assign's the arrays.

 

$id = array(1001,1002,1003);

$smarty->assign('custid',$id);

 

$fullnames = array('John Smith','Jack Jones','Jane Munson');

$smarty->assign('name',$fullnames);

 

$addr = array('253 N 45th', '417 Mulberry ln', '5605 apple st');

$smarty->assign('address',$addr);

 

$types = array(

array( 'home phone', 'cell phone', 'e-mail'), array( 'home phone', 'web'),

array( 'cell phone')

);

$smarty->assign('contact_type', $types);

 

$info = array(

array('555-555-5555', '666-555-5555', 'john@myexample.com'),

array( '123-456-4', 'www.example.com'),

array( '0457878')

);

$smarty->assign('contact_info', $info);

In this template, $contact_type[customer] is an array of contact types for the current customer.

{?s>ection name=customer loop=$custid}

<hr>

id: {$custid[customer]}<br /> name: {$name[customer]}<br />

address: {$address[customer]}<br />

{section name=contact loop=$contact_type[customer]}

{$contact_type[customer][contact]}: {$contact_info[customer][contact]}<br />

{/section}

{T<h/hers>eabcotvieoenxa}mple will output:

id: 1000<br />

name: John Smith<br /> address: 253 N 45th<br />

home phone: 555-555-5555<br /> cell phone: 666-555-5555<br />

e-mail: john@myexample.com<br />

<hr>

id: 1001<br />

name: Jack Jones<br /> address: 417 Mulberry ln<br />

home phone: 123-456-4<br /> web: www.example.com<br />

<hr>

id: 1002<br />

name: Jane Munson<br /> address: 5605 apple st<br />

cell phone: 0457878<br />

 

Example 7.66. Database example with a {sectionelse}

 

Results of a database search (eg ADODB or PEAR) are assigned to Smarty

 

 

 

<?php

$sql = 'select id, name, home, cell, email from contacts '

."where name like '$foo%' ";

$smarty->assign('contacts', $db->getAll($sql));

?>

 

 

The template to output the database result in a HTML table

 

 

 

<table>

<tr><th>&nbsp;</th><th>Name></th><th>Home</th><th>Cell</th><th>Email</th></tr>

{section name=co loop=$contacts}

<tr>

<td><a href="view.php?id={$contacts[co].id}">view<a></td>

<td>{$contacts[co].name}</td>

<td>{$contacts[co].home}</td>

<td>{$contacts[co].cell}</td>

<td>{$contacts[co].email}</td>

<tr>

{sectionelse}

<tr><td colspan="5">No items found</td></tr>

{/section}

</table>

 

 

.index

contains the current array index, starting with zero or the attribute if given. It increments by one or by the attribute if given.

 

Note

If the and properties are not modified, then this works the same as the property, except it starts at zero instead of one.

 

Example 7.67. {section} index property

Note

$custid[customer.index] and $custid[customer] are identical.

 

 

{section name=customer loop=$custid}

{$smarty.section.customer.index} id: {$custid[customer]}<br />

{/section}

 

 

 

The above example will output:

 

 

 

0 id: 1000<br /> 1 id: 1001<br /> 2 id: 1002<br />

 

 

 

.index_prev

 

 

.index_next

is the previous loop index. On the first loop, this is set to -1.

 

is the next loop index. On the last loop, this is still one more than the current index, respecting the setting of the attribute, if given.

 

Example 7.68. index, index_next and index_prev properties

 

 

<?php

$data = array(1001,1002,1003,1004,1005);

$smarty->assign('rows',$data);

?>

 

 

Template to output the above array in a table

 

 

 

{* $rows[row.index] and $rows[row] are identical in meaning *}

<table>

<tr>

<th>index</th><th>id</th>

<th>index_prev</th><th>prev_id</th>

<th>index_next</th><th>next_id</th>

</tr>

{section name=row loop=$rows}

<tr>

<td>{$smarty.section.row.index}</td><td>{$rows[row]}</td>

<td>{$smarty.section.row.index_prev}</td><td>{$rows[row.index_prev]}</td>

<td>{$smarty.section.row.index_next}</td><td>{$rows[row.index_next]}</td>

</tr>

{/section}

</table>

 

 

 

The above example will output a table containing the following:

 

 

 

index

id

index_prev

prev_id

index_next

next_id

0

1001

-1

 

1

1002

1

1002

0

1001

2

1003

2

1003

1

1002

3

1004

3

1004

2

1003

4

1005

4

1005

3

1004

5

 

 

 

.iteration

 

 

Note

contains the current loop iteration and starts at one.

 

This is not affected by the {section} properties , and , unlike the property. also starts with one instead of zero unlike . is an alias to , they are identical.

 

Example 7.69. A section's iteration property

 

<?php

// array of 3000 to 3015

$id = range(3000,3015);

$smarty->assign('arr',$id);

?>

Template to output every other element of the $arr array as step=2

 

{section name=cu loop=$arr start=5 step=2} iteration={$smarty.section.cu.iteration} index={$smarty.section.cu.index} id={$custid[cu]}<br />

{/section}

 

The above example will output:

 

iteration=1 index=5 id=3005<br /> iteration=2 index=7 id=3007<br /> iteration=3 index=9 id=3009<br /> iteration=4 index=11 id=3011<br /> iteration=5 index=13 id=3013<br /> iteration=6 index=15 id=3015<br />

 

Another example that uses the property to output a table header block every five rows.

 

<table>

{section name=co loop=$contacts}

{if $smarty.section.co.iteration is div by 5}

<tr><th>&nbsp;</th><th>Name></th><th>Home</th><th>Cell</th><th>Email</th></tr>

{/if}

<tr>

<td><a href="view.php?id={$contacts[co].id}">view<a></td>

<td>{$contacts[co].name}</td>

<td>{$contacts[co].home}</td>

<td>{$contacts[co].cell}</td>

<td>{$contacts[co].email}</td>

<tr>

{/section}

</table>

 

An that uses the property to alternate a text color every third row.

 

<table>

{section name=co loop=$contacts}

{if $smarty.section.co.iteration is even by 3}

<span style="color: #ffffff">{$contacts[co].name}</span>

{else}

<span style="color: #dddddd">{$contacts[co].name}</span>

{/if}

{/section}

</table>

 

Note

The "is div by" syntax is a simpler alternative to the PHP mod operator syntax. The mod operator is allowed: {if $smarty.section.co.iteration % 5 == 1} will work just the same.

Note

 

 

.first

You can also use "is odd by" to reverse the alternating.

 

 

.last

is set to TRUE if the current {section} iteration is the initial one.

 

is set to TRUE if the current section iteration is the final one.

 

Example 7.70. {section} property first and last

This example loops the $customers array, outputs a header block on the first iteration and on the last outputs the footer block. Also uses the property.

 

 

 

{section name=customer loop=$customers}

{if $smarty.section.customer.first}

<table>

<tr><th>id</th><th>customer</th></tr>

{/if}

 

<tr>

<td>{$customers[customer].id}}</td>

<td>{$customers[customer].name}</td>

</tr>

 

{if $smarty.section.customer.last}

<tr><td></td><td>{$smarty.section.customer.total} customers</td></tr>

</table>

{/if}

{/section}

 

 

 

.rownum

 

 

.loop

contains the current loop iteration, starting with one. It is an alias to , they work identically.

 

contains the last index number that this {section} looped. This can be used inside or after the

{section}.

 

Example 7.71. {section} property loop

 

 

{section name=customer loop=$custid}

{$smarty.section.customer.index} id: {$custid[customer]}<br />

{/section}

There are {$smarty.section.customer.loop} customers shown above.

 

 

 

The above example will output:

 

 

 

0 id: 1000<br /> 1 id: 1001<br /> 2 id: 1002<br />

There are 3 customers shown above.

 

 

 

.show

is used as a parameter to section and is a boolean value. If FALSE, the section will not be displayed.

If there is a {sectionelse} present, that will be alternately displayed.

 

Example 7.72. show property

Boolean $show_customer_info has been passed from the PHP application, to regulate whether or not this section shows.

 

 

 

{section name=customer loop=$customers show=$show_customer_info}

{$smarty.section.customer.rownum} id: {$customers[customer]}<br />

{/section}

 

{if $smarty.section.customer.show} the section was shown.

{else}

the section was not shown.

{/if}

 

 

 

The above example will output:

 

 

 

1 id: 1000<br /> 2 id: 1001<br /> 3 id: 1002<br />

 

the section was shown.

 

 

.total

 

 

 

contains the number of iterations that this {section} will loop. This can be used inside or after a {section}.

 

Example 7.73. total property example

 

 

{section name=customer loop=$custid step=2}

{$smarty.section.customer.index} id: {$custid[customer]}<br />

{/section}

There are {$smarty.section.customer.total} customers shown above.

 

 

 

See also {foreach}, {for} and .

{strip}

Many times web designers run into the issue where white space and carriage returns affect the output of the rendered HTML (browser "features"), so you must run all your tags together in the template to get the desired results. This usually ends up in unreadable or unmanageable templates.

 

Anything within {strip}{/strip} tags are stripped of the extra spaces or carriage returns at the beginnings and ends of the lines before they are displayed. This way you can keep your templates readable, and not worry about extra white space causing problems.

 

Note

{strip}{/strip} does not affect the contents of template variables, see the strip modifier instead.

 

Example 7.74. {strip} tags

 

 

{* the following will be all run into one line upon output *}

{strip}

<table border='0'>

<tr>

<td>

<a href="{$url}">

<font color="red">This is a test</font>

</a>

</td>

</tr>

</table>

{/strip}

 

 

 

The above example will output:

 

 

 

<table border='0'><tr><td><a href="http://. snipped...</a></td></tr></table>

 

 

 

Notice that in the above example, all the lines begin and end with HTML tags. Be aware that all the lines are run together. If you have plain text at the beginning or end of any line, they will be run together, and may not be desired results.

 

See also the strip modifier.

{while}

{while} loopss in Smarty have much the same flexibility as PHP while [http://php.net/while] statements, with a few added features for the template engine. Every {while} must be paired with a matching {/ while}. All PHP conditionals and functions are recognized, such as ||, or, &&, and, is_array(), etc.

The following is a list of recognized qualifiers, which must be separated from surrounding elements by spaces. Note that items listed in [brackets] are optional. PHP equivalents are shown where applicable.

 

Qualifier

Alternates

Syntax Example

Meaning

PHP Equivalent

==

eq

$a eq $b

equals

==

 

 

Qualifier

Alternates

Syntax Example

Meaning

PHP Equivalent

!=

ne, neq

$a neq $b

not equals

!=

>

gt

$a gt $b

greater than

>

<

lt

$a lt $b

less than

<

>=

gte, ge

$a ge $b

greater than or equal

>=

<=

lte, le

$a le $b

less than or equal

<=

===

 

$a === 0

check for identity

===

!

not

not $a

negation (unary)

!

%

mod

$a mod $b

modulous

%

is [not] div by

 

$a is not div by 4

divisible by

$a % $b == 0

is [not] even

 

$a is not even

[not] an even number (unary)

$a % 2 == 0

is [not] even by

 

$a is not even by $b

grouping level [not] even

($a / $b) % 2 == 0

is [not] odd

 

$a is not odd

[not] an odd number (unary)

$a % 2 != 0

is [not] odd by

 

$a is not odd by $b

[not] an odd grouping

($a / $b) % 2 != 0

 

Example 7.75. {while} loop

 

 

 

{while $foo > 0}

{$foo--}

{/while}

 

 

 

The above example will count down the value of $foo until 1 is reached. See also {foreach} and {for}.

 

 

Chapter 8. Custom Functions

Smarty comes with several custom plugin functions that you can use in the templates.

 

{counter}

{counter} is used to print out a count. {counter} will remember the count on each iteration. You can adjust the number, the interval and the direction of the count, as well as determine whether or not to print the value. You can run multiple counters concurrently by supplying a unique name for each one. If you do not supply a name, the name “default” will be used.

 

If  you supply the attribute, the output of the {counter} function will be assigned to this template variable instead of being output to the template.

 

 

Attribute Name

Type

Required

Default

Description

name

string

No

default

The name of the counter

start

number

No

1

The initial number to start counting from

skip

number

No

1

The interval to count by

direction

string

No

up

The direction to count (up/down)

print

boolean

No

 

Whether or not to print the value

assign

string

No

n/a

the template variable the output will be assigned to

 

Example 8.1. {counter}

 

 

{* initialize the count *}

{counter start=0 skip=2}<br />

{counter}<br />

{counter}<br />

{counter}<br />

 

 

 

this will output:

 

 

 

0<br /> 2<br /> 4<br /> 6<br />

 

 

{cycle}

{cycle} is used to alternate a set of values. This makes it easy to for example, alternate between two or more colors in a table, or cycle through an array of values.

 

Attribute Name

Type

Required

Default

Description

name

string

No

default

The name of the cycle

values

mixed

Yes

N/A

The values to cycle through, either a comma delimited list (see delimiter attribute), or an array of values

print

boolean

No

 

Whether to print the value or not

advance

boolean

No

 

Whether or not to advance to the next value

delimiter

string

No

,

The delimiter  to use in the values attribute

assign

string

No

n/a

The template variable the output will be assigned to

reset

boolean

No

 

The cycle will be set to the first value and not advanced

 

You can {cycle} through more than one set of values in a template by supplying a attribute. Give each {cycle} an unique .
You can force the current value not to print with the attribute set to FALSE. This would be useful for silently skipping a value.
The attribute is used to repeat a value. When set to FALSE, the next call to {cycle} will print the same value.
If you supply the attribute, the output of the {cycle} function will be assigned to a template variable instead of being output to the template.
 

Example 8.2. {cycle}

 

 

{section name=rows loop=$data}

<tr class="{cycle values="odd,even"}">

<td>{$data[rows]}</td>

</tr>

{/section}

 

 

 

The above template would output:

 

 

 

<tr class="odd">

<td>1</td>

</tr>

<tr class="even">

<td>2</td>

</tr>

<tr class="odd">

<td>3</td>

</tr>

 

 

 

{eval}

{eval} is used to evaluate a variable as a template. This can be used for things like embedding template tags/variables into variables or tags/variables into config file variables.

If you supply the attribute, the output of the {eval} function will be assigned to this template variable instead of being output to the template.

 

Attribute Name

Type

Required

Default

Description

var

mixed

Yes

n/a

Variable (or string) to evaluate

assign

string

No

n/a

The template variable the output will be assigned to

 

Technical Note

Evaluated variables are treated the same as templates. They follow the same escapement and security features just as if they were templates.
 

Evaluated variables are compiled on every invocation, the compiled versions are not saved! However if you have caching enabled, the output will be cached with the rest of the template.
 

Example 8.3. {eval}

 

The contents of the config file, setup.conf.

 

 

emphstart = <strong> emphend = </strong>

title = Welcome to {$company}'s home page!

ErrorCity = You must supply a {#emphstart#}city{#emphend#}. ErrorState = You must supply a {#emphstart#}state{#emphend#}.

 

 

 

Where the template is:

 

 

 

{config_load file='setup.conf'}

 

{eval var=$foo}

{eval var=#title#}

{eval var=#ErrorCity#}

{eval var=#ErrorState# assign='state_error'}

{$state_error}

 

 

 

The above template will output:

 

 

 

This is the contents of foo.

Welcome to Foobar Pub & Grill's home page! You must supply a <strong>city</strong>.

You must supply a <strong>state</strong>.

 

Example 8.4. Another {eval} example

This outputs the server name (in uppercase) and IP. The assigned variable could be from a database query.

 

 

 

<?php

$str = 'The server name is {$smarty.server.SERVER_NAME|upper} '

.'at {$smarty.server.SERVER_ADDR}';

$smarty->assign('foo',$str);

?>

 

 

 

Where the template is:

 

 

 

{eval var=$foo}

 

 

 

{fetch}

{fetch} is used to retrieve files from the local file system, http, or ftp and display the contents.

If the file name begins with , the web site page will be fetched and displayed.
 

Note

This will not support http redirects, be sure to include a trailing slash on your web page fetches where necessary.

 

If the file name begins with , the file will be downloaded from the ftp server and displayed.
 

For local files, either a full system file path must be given, or a path relative to the executed php script.
 

Note

If security is enabled and you are fetching a file from the local file system, {fetch} will only allow files from within the path of the securty policy. See the Security section for details.

 

If the attribute is set, the output of the {fetch} function will be assigned to this template variable instead of being output to the template.
 

Attribute Name

Type

Required

Default

Description

file

string

Yes

n/a

The file, http or ftp site to fetch

assign

string

No

n/a

The template variable the output will be assigned to

 

Example 8.5. {fetch} examples

 

 

{* include some javascript in your template *}

{fetch file='/export/httpd/www.example.com/docs/navbar.js'}

 

{* embed some weather text in your template from another web site *}

{fetch file='http://www.myweather.com/68502/'}

 

{* fetch a news headline file via ftp *}

{fetch file='ftp://user:password@ftp.example.com/path/to/currentheadlines.txt'}

{* as above but with variables *}

{fetch file="ftp://`$user`:`$password`@`$server`/`$path`"}

 

{* assign the fetched contents to a template variable *}

{fetch file='http://www.myweather.com/68502/' assign='weather'}

{if $weather ne ''}

<div id="weather">{$weather}</div>

{/if}

 

 

 

See also {capture}, {eval}, {assign} and fetch().

{html_checkboxes}

{html_checkboxes} is a custom function that creates an html checkbox group with provided data. It takes care of which item(s) are selected by default as well.

 

Attribute Name

Type

Required

Default

Description

name

string

No

checkbox

Name of checkbox list

values

array

Yes, unless using options attribute

n/a

An  array  of  values for checkbox buttons

output

array

Yes, unless using options attribute

n/a

An  array  of  output for checkbox buttons

selected

string/array

No

empty

The selected checkbox element(s)

options

associative array

Yes, unless using values and output

n/a

An associative array of values and output

separator

string

No

empty

String     of     text to separate each checkbox item

assign

string

No

empty

Assign checkbox tags to an array instead of output

 

 

Attribute Name

Type

Required

Default

Description

labels

boolean

No

 

Add <label>-tags to the output

 

Required attributes are and , unless you use instead.
 

All output is XHTML compliant.
 

All parameters that are not in the list above are printed as name/value-pairs inside each of the created
<input>-tags.

 

Example 8.6. {html_checkboxes}

 

<?php

 

$smarty->assign('cust_ids', array(1000,1001,1002,1003));

$smarty->assign('cust_names', array(

'Joe Schmoe', 'Jack Smith', 'Jane Johnson', 'Charlie Brown')

);

$smarty->assign('customer_id', 1001);

 

?>

 

where template is

 

{html_checkboxes name='id' values=$cust_ids output=$cust_names selected=$customer_id separator='<br />'}

 

or where PHP code is:

 

<?php

 

$smarty->assign('cust_checkboxes', array(

 

1000

=>

'Joe Schmoe',

1001

=>

'Jack Smith',

1002

=>

'Jane Johnson',

1003

=>

'Charlie Brown')

);

$smarty->assign('customer_id', 1001);

 

?>

 

and the template is

 

{html_checkboxes name='id' options=$cust_checkboxes selected=$customer_id separator='<br />'}

 

both examples will output:

 

<label><input type="checkbox" name="id[]" value="1000" />Joe Schmoe</label><br />

<label><input type="checkbox" name="id[]" value="1001" checked="checked" />Jack

<br />

<label><input type="checkbox" name="id[]" value="1002" />Jane Johnson</label><br /

<label><input type="checkbox" name="id[]" value="1003" />Charlie Brown</label><br

 

Example 8.7. Database example (eg PEAR or ADODB):

 

 

<?php

 

$sql = 'select type_id, types from contact_types order by type';

$smarty->assign('contact_types',$db->getAssoc($sql));

 

$sql = 'select contact_id, contact_type_id, contact '

.'from contacts where contact_id=12';

$smarty->assign('contact',$db->getRow($sql));

 

?>

 

 

 

The results of the database queries above would be output with.

 

 

 

{html_checkboxes name='contact_type_id' options=$contact_types selected=$contact.contact_type_id separator='<br />'}

 

See also {html_radios} and {html_options}

{html_image}

{html_image} is a custom function that generates an HTML <img> tag. The and are automatically calculated from the image file if they are not supplied.

 

Attribute Name

Type

Required

Default

Description

file

string

Yes

n/a

name/path to image

height

string

No

actual image height

Height image

to

display

width

string

No

actual image width

Width image

to

display

basedir

string

no

web server doc root

Directory to base relative paths from

alt

string

no

“”

Alternative description of the image

href

string

no

n/a

href value to link the image to

path_prefix

string

no

n/a

Prefix path

for

output

path of the securty policy. See the Security section for details.
 

is the href value to link the image to. If link is supplied, an <a href="LINKVALUE"><a>
tag is placed around the image tag.

 

is an optional prefix string you can give the output path. This is useful if you want to supply a different server name for the image.
 

All parameters that are not in the list above are printed as name/value-pairs inside the created <img> tag.
Technical Note

{html_image} requires a hit to the disk to read the image and calculate the height and width. If you don't use template caching, it is generally better to avoid {html_image} and leave image tags static for optimal performance.

 

Example 8.8. {html_image} example

 

 

{html_image file='pumpkin.jpg'}

{html_image file='/path/from/docroot/pumpkin.jpg'}

{html_image file='../path/relative/to/currdir/pumpkin.jpg'}

 

 

 

Example output of the above template would be:

 

 

 

<img src="pumpkin.jpg" alt="" width="44" height="68" />

<img src="/path/from/docroot/pumpkin.jpg" alt="" width="44" height="68" />

<img src="../path/relative/to/currdir/pumpkin.jpg" alt="" width="44" height="68" /

 

 

 

{html_options}

{html_options} is a custom function that creates the html <select><option> group with the assigned data. It takes care of which item(s) are selected by default as well.

 

Attribute Name

Type

Required

Default

Description

values

array

Yes, unless using options attribute

n/a

An array of values for dropdown

output

array

Yes, unless using options attribute

n/a

An array of output for dropdown

selected

string/array

No

empty

The selected option element(s)

options

associative array

Yes, unless using values and output

n/a

An associative array of values and output

name

string

No

empty

Name of select group

 

Required attributes are and , unless you use the combined instead.
 

If the optional attribute is given, the <select></select> tags are created, otherwise ONLY the <option> list is generated.
 

If a given value is an array, it will treat it as an html <optgroup>, and display the groups. Recursion is supported with <optgroup>.
 

All parameters that are not in the list above are printed as name/value-pairs inside the <select> tag. They are ignored if the optional is not given.
 

All output is XHTML compliant.
 

Example 8.9. Associative array with the options attribute

 

 

<?php

$smarty->assign('myOptions', array(

1800

=>

'Joe Schmoe',

9904

=>

'Jack Smith',

2003

=>

'Charlie Brown')

);

 

 

$smarty->assign('mySelect', 9904);

?>

 

 

 

The following template will generate a drop-down list. Note the presence of the attribute which creates the <select> tags.

 

 

{html_options name=foo options=$myOptions selected=$mySelect}

 

 

 

Output of the above example would be:

 

 

 

<select name="foo">

<option label="Joe Schmoe" value="1800">Joe Schmoe</option>

<option label="Jack Smith" value="9904" selected="selected">Jack Smith</option>

<option label="Charlie Brown" value="2003">Charlie Brown</option>

</select>

 

Example 8.10. Dropdown with seperate arrays for values and ouptut

 

 

<?php

$smarty->assign('cust_ids', array(56,92,13));

$smarty->assign('cust_names', array(

'Joe Schmoe', 'Jane Johnson', 'Charlie Brown'));

$smarty->assign('customer_id', 92);

?>

 

 

 

The above arrays would be output with the following template (note the use of the php count() [http:// php.net/function.count] function as a modifier to set the select size).

 

 

 

<select name="customer_id" size="{$cust_names|@count}">

{html_options values=$cust_ids output=$cust_names selected=$customer_id}

</select>

 

 

 

The above example would output:

 

 

 

<select name="customer_id" size="3">

<option label="Joe Schmoe" value="56">Joe Schmoe</option>

<option label="Jack Smith" value="92" selected="selected">Jane Johnson</option

<option label="Charlie Brown" value="13">Charlie Brown</option>

</select>

 

Example 8.11. Database example (eg ADODB or PEAR)

 

 

<?php

 

$sql = 'select type_id, types from contact_types order by type';

$smarty->assign('contact_types',$db->getAssoc($sql));

 

$sql = 'select contact_id, name, email, contact_type_id from contacts where contact_id='.$contact_id;

$smarty->assign('contact',$db->getRow($sql));

 

?>

 

 

Where a template could be as follows. Note the use of the truncate modifier.

 

 

<select name="type_id">

<option value='null'>-- none --</option>

{html_options options=$contact_types|truncate:20 selected=$contact.type_id}

</select>

 

Example 8.12. Dropdown's with <optgroup>

 

 

<?php

$arr['Sport'] = array(6 => 'Golf', 9 => 'Cricket',7 => 'Swim');

$arr['Rest'] = array(3 => 'Sauna',1 => 'Massage');

$smarty->assign('lookups', $arr);

$smarty->assign('fav', 7);

?>

 

 

 

The script above and the following template

 

 

 

{html_options name=foo options=$lookups selected=$fav}

 

 

 

would output:

 

 

 

<select name="foo">

<optgroup label="Sport">

<option label="Golf" value="6">Golf</option>

<option label="Cricket" value="9">Cricket</option>

<option label="Swim" value="7" selected="selected">Swim</option>

</optgroup>

<optgroup label="Rest">

<option label="Sauna" value="3">Sauna</option>

<option label="Massage" value="1">Massage</option>

</optgroup>

</select>

 

 

See also {html_checkboxes} and {html_radios}

 

{html_radios}

{html_radios} is a custom function that creates a HTML radio button group. It also takes care of which item is selected by default as well.

 

 

Attribute Name

Type

Required

Default

Description

name

string

No

radio

Name of radio list

values

array

Yes, unless using options attribute

n/a

An array of values for radio buttons

output

array

Yes, unless using options attribute

n/a

An array of output for radio buttons

 

 

Attribute Name

Type

Required

Default

Description

selected

string

No

empty

The selected radio element

options

associative array

Yes, unless using values and output

n/a

An associative array of values and output

separator

string

No

empty

String of text to separate each radio item

assign

string

No

empty

Assign radio tags to an array instead of output

 

Required attributes are and , unless you use instead.
 

All output is XHTML compliant.
 

All parameters that are not in the list above are output as name/value-pairs inside each of the created
<input>-tags.

 

Example 8.13. {html_radios} first example

 

 

<?php

 

$smarty->assign('cust_ids', array(1000,1001,1002,1003));

$smarty->assign('cust_names', array(

'Joe Schmoe', 'Jack Smith', 'Jane Johnson', 'Charlie Brown')

);

$smarty->assign('customer_id', 1001);

 

?>

 

 

 

Where template is:

 

 

 

{html_radios name='id' values=$cust_ids output=$cust_names selected=$customer_id separator='<br />'}

 

Example 8.14. {html_radios} second example

 

 

<?php

 

$smarty->assign('cust_radios', array(

1000 => 'Joe Schmoe', 1001 => 'Jack Smith', 1002 => 'Jane Johnson',

1003 => 'Charlie Brown'));

$smarty->assign('customer_id', 1001);

 

?>

 

 

 

Where template is:

 

 

 

{html_radios name='id' options=$cust_radios selected=$customer_id separator='<br />'}

 

 

 

Both examples will output:

 

 

 

<label for="id_1000">

<input type="radio" name="id" value="1000" id="id_1000" />Joe Schmoe</label><br />

<label for="id_1001"><input type="radio" name="id" value="1001" id="id_1001" check

<label for="id_1002"><input type="radio" name="id" value="1002" id="id_1002" />Jan

<label for="id_1003"><input type="radio" name="id" value="1003" id="id_1003" />Cha

 

Example 8.15. {html_radios} - Database example (eg PEAR or ADODB):

 

 

<?php

 

$sql = 'select type_id, types from contact_types order by type';

$smarty->assign('contact_types',$db->getAssoc($sql));

 

$sql = 'select contact_id, name, email, contact_type_id '

.'from contacts where contact_id='.$contact_id;

$smarty->assign('contact',$db->getRow($sql));

 

?>

 

 

 

The variable assigned from the database above would be output with the template:

 

 

{html_radios name='contact_type_id' options=$contact_types selected=$contact.contact_type_id separator='<br />'}

 

 

See also {html_checkboxes} and {html_options}

{html_select_date}

{html_select_date} is a custom function that creates date dropdowns. It can display any or all of year, month, and day. All parameters that are not in the list below are printed as name/value-pairs inside the <select> tags of day, month and year.

 

Attribute Name

Type

Required

Default

Description

prefix

string

No

Date_

What to prefix the var name with

time

timestamp/ YYYY-MM-DD

No

current time in unix timestamp or YYYY-

MM-DD format

What date/time to use

start_year

string

No

current year

The first year in the dropdown, either year number, or relative to current year (+/- N)

end_year

string

No

same as start_year

The last year in the dropdown, either year number, or relative to current year (+/- N)

display_days

boolean

No

TRUE

Whether to display days or not

 

 

Attribute Name

Type

Required

Default

Description

display_months

boolean

No

TRUE

Whether to display months or not

display_years

boolean

No

TRUE

Whether to display years or not

month_format

string

No

%B

What format the month should be in (strftime)

day_format

string

No

%02d

What format the day output should be in (sprintf)

day_value_format

string

No

%d

What format the day value should be in (sprintf)

year_as_text

boolean

No

FALSE

Whether or not to display the year as text

reverse_years

boolean

No

FALSE

Display years in reverse order

field_array

string

No

null

If a name is given, the select boxes will be drawn such that the results will be returned to PHP in the form of name[Day], name[Year], name[Month].

day_size

string

No

null

Adds size attribute to select tag if given

month_size

string

No

null

Adds size attribute to select tag if given

year_size

string

No

null

Adds size attribute to select tag if given

all_extra

string

No

null

Adds extra attributes to all select/input tags if given

day_extra

string

No

null

Adds extra attributes to select/ input tags if given

month_extra

string

No

null

Adds extra attributes to select/ input tags if given

year_extra

string

No

null

Adds extra attributes to select/ input tags if given

 

 

Attribute Name

Type

Required

Default

Description

field_order

string

No

MDY

The order in which to display the fields

field_separator

string

No

\n

String printed between different fields

month_value_format

string

No

%m

strftime() format of the month values, default is %m for month numbers.

year_empty

string

No

null

If  supplied  then the first element of the year's select- box has this value as  it's  label  and  “” as it's value.  This is useful to make the select-box read “Please select a year” for example. Note that you can use values like “- MM-DD” as time- attribute to indicate an unselected year.

month_empty

string

No

null

If supplied then the first element of the month's select-box has this value as it's label and “” as it's value. . Note that you can use values like “YYYY--DD”

as   time-attribute to indicate an unselected month.

day_empty

string

No

null

If supplied then the first element of the day's select-box has this value as it's label  and  “”  as  it's value. Note that you can use values like “YYYY-MM-”

as   time-attribute to indicate an unselected day.

 

Note

There is an useful php function on the date tips page for converting {html_select_date}

form values to a timestamp.

 

Example 8.16. {html_select_date}

 

Template code

 

 

 

{html_select_date}

 

 

 

This will output:

 

 

 

<select name="Date_Month">

<option value="1">January</option>

<option value="2">February</option>

<option value="3">March</option>

..... snipped .....

<option value="10">October</option>

<option value="11">November</option>

<option value="12" selected="selected">December</option>

</select>

<select name="Date_Day">

<option value="1">01</option>

<option value="2">02</option>

<option value="3">03</option>

..... snipped .....

<option value="11">11</option>

<option value="12">12</option>

<option value="13" selected="selected">13</option>

<option value="14">14</option>

<option value="15">15</option>

..... snipped .....

<option value="29">29</option>

<option value="30">30</option>

<option value="31">31</option>

</select>

<select name="Date_Year">

<option value="2006" selected="selected">2006</option>

</select>

 

Example 8.17. {html_select_date} second example

 

 

{* start and end year can be relative to current year *}

{html_select_date prefix='StartDate' time=$time start_year='-5' end_year='+1' display_days=false}

 

 

 

With 2000 as the current year the output:

 

 

 

<select name="StartDateMonth">

<option value="1">January</option>

<option value="2">February</option>

.... snipped ....

<option value="11">November</option>

<option value="12" selected="selected">December</option>

</select>

<select name="StartDateYear">

<option value="1995">1995</option>

.... snipped ....

<option value="1999">1999</option>

<option value="2000" selected="selected">2000</option>

<option value="2001">2001</option>

</select>

 

 

 

See also {html_select_time}, date_format, and the date tips page.

{html_select_time}

{html_select_time} is a custom function that creates time dropdowns for you. It can display any or all of hour, minute, second and meridian.

 

The attribute can have different formats. It can be a unique timestamp, a string of the format

YYYYMMDDHHMMSS or a string that is parseable by PHP's strtotime() [http://php.net/strtotime].

 

Attribute Name

Type

Required

Default

Description

prefix

string

No

Time_

What to prefix the var name with

time

timestamp

No

current time

What date/time to use

display_hours

boolean

No

TRUE

Whether or not to display hours

display_minutes

boolean

No

TRUE

Whether or not to display minutes

display_seconds

boolean

No

TRUE

Whether or not to display seconds

 

 

Attribute Name

Type

Required

Default

Description

display_meridian

boolean

No

TRUE

Whether   or   not  to display meridian (am/pm)

use_24_hours

boolean

No

TRUE

Whether or not to use 24 hour clock

minute_interval

integer

No

1

Number interval in minute dropdown

second_interval

integer

No

1

Number interval in second dropdown

field_array

string

No

n/a

Outputs values to array of this name

all_extra

string

No

null

Adds extra attributes to select/ input tags if given

hour_extra

string

No

null

Adds extra attributes to select/ input tags if given

minute_extra

string

No

null

Adds extra attributes to select/ input tags if given

second_extra

string

No

null

Adds extra attributes to select/ input tags if given

meridian_extra

string

No

null

Adds extra attributes to select/ input tags if given

 

Example 8.18. {html_select_time}

 

 

{html_select_time use_24_hours=true}

 

 

 

At 9:20 and 23 seconds in the morning the template above would output:

 

 

 

<select name="Time_Hour">

<option value="00">00</option>

<option value="01">01</option>

... snipped ....

<option value="08">08</option>

<option value="09" selected>09</option>

<option value="10">10</option>

... snipped ....

<option value="22">22</option>

<option value="23">23</option>

</select>

<select name="Time_Minute">

<option value="00">00</option>

<option value="01">01</option>

... snipped ....

<option value="19">19</option>

<option value="20" selected>20</option>

<option value="21">21</option>

... snipped ....

<option value="58">58</option>

<option value="59">59</option>

</select>

<select name="Time_Second">

<option value="00">00</option>

<option value="01">01</option>

... snipped ....

<option value="22">22</option>

<option value="23" selected>23</option>

<option value="24">24</option>

... snipped ....

<option value="58">58</option>

<option value="59">59</option>

</select>

<select name="Time_Meridian">

<option value="am" selected>AM</option>

<option value="pm">PM</option>

</select>

 

 

 

See also , {html_select_date} and the date tips page.

 

{html_table}

{html_table} is a custom function that dumps an array of data into an HTML <table>.

 

Attribute Name

Type

Required

Default

Description

loop

array

Yes

n/a

Array of data to loop through

cols

mixed

No

3

Number of columns in   the    table    or a comma-separated list of column heading names or an array of column heading names.if the cols-attribute is empty, but  rows are given, then the number of cols is computed by the number of  rows and the number of elements to display to be just enough cols to display all elements. If both, rows   and   cols, are omitted cols defaults to 3. if given as a list or array, the number of columns is computed from the number of elements in the list or array.

rows

integer

No

empty

Number  of  rows  in  the   table.   if the rows-attribute is empty, but cols are given, then the number   of   rows is  computed  by  the number of cols and the number of elements to display to be just enough rows to display all elements.

inner

string

No

cols

Direction of consecutive elements in the loop-array to be

 

 

Attribute Name

Type

Required

Default

Description

 

 

 

 

rendered. cols

means elements are displayed col-by- col. rows means elements are displayed row-by- row.

caption

string

No

empty

Text to be used for the <caption> element of the table

table_attr

string

No

border="1"

Attributes for

<table> tag

th_attr

string

No

empty

Attributes for <th> tag (arrays are cycled)

tr_attr

string

No

empty

attributes for <tr> tag (arrays are cycled)

td_attr

string

No

empty

Attributes for <td> tag (arrays are cycled)

trailpad

string

No

&nbsp;

Value to pad the trailing cells on last row with (if any)

hdir

string

No

right

Direction of each row to be rendered. possible values: right (left-to-right), and left (right-to- left)

vdir

string

No

down

Direction of each column to be rendered. possible values: down (top- to-bottom), up (bottom-to-top)

 

The attribute determines how many columns will be in the table.
 

The , and values determine the attributes given to the <table>,
<tr> and <td> tags.

 

If or are arrays, they will be cycled through.
 

is the value put into the trailing cells on the last table row if there are any present.
 

Example 8.19. {html_table}

 

<?php

$smarty->assign( 'data', array(1,2,3,4,5,6,7,8,9) );

$smarty->assign( 'tr', array('bgcolor="#eeeeee"','bgcolor="#dddddd"') );

$smarty->display('index.tpl');

?>

 

The variables assigned from php could be displayed as these three examples demonstrate. Each example shows the template followed by output.

 

{**** Example One ****}

{html_table loop=$data}

 

<table border="1">

<tbody>

<tr><td>1</td><td>2</td><td>3</td></tr>

<tr><td>4</td><td>5</td><td>6</td></tr>

<tr><td>7</td><td>8</td><td>9</td></tr>

</tbody>

</table>

 

 

{**** Example Two ****}

{html_table loop=$data cols=4 table_attr='border="0"'}

 

<table border="0">

<tbody>

<tr><td>1</td><td>2</td><td>3</td><td>4</td></tr>

<tr><td>5</td><td>6</td><td>7</td><td>8</td></tr>

<tr><td>9</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>

</tbody>

</table>

 

 

{**** Example Three ****}

{html_table loop=$data cols="first,second,third,fourth" tr_attr=$tr}

 

<table border="1">

<thead>

<tr>

<th>first</th><th>second</th><th>third</th><th>fourth</th>

</tr>

</thead>

<tbody>

<tr bgcolor="#eeeeee"><td>1</td><td>2</td><td>3</td><td>4</td></tr>

<tr bgcolor="#dddddd"><td>5</td><td>6</td><td>7</td><td>8</td></tr>

<tr bgcolor="#eeeeee"><td>9</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>

</tbody>

</table>

 

{mailto}

{mailto} automates the creation of a mailto: anchor links and optionally encodes them. Encoding emails makes it more difficult for web spiders to lift email addresses off of a site.

 

Technical Note

Javascript is probably the most thorough form of encoding, although you can use hex encoding too.

 

 

 

 

 

 

 

 

 

 

 

 

rcode.

 

Example 8.20. {mailto} example lines followed by the result

 

 

{mailto address="me@example.com"}

<a href="mailto:me@example.com" >me@example.com</a>

 

{mailto address="me@example.com" text="send me some mail"}

<a href="mailto:me@example.com" >send me some mail</a>

 

{mailto address="me@example.com" encode="javascript"}

<script type="text/javascript" language="javascript"> eval(unescape('%64%6f% ... snipped ...%61%3e%27%29%3b'))

</script>

 

{mailto address="me@example.com" encode="hex"}

<a href="mailto:%6d%65.. snipped..3%6f%6d">&#x6d;&..snipped...#x6f;&#x6d;</a>

 

{mailto address="me@example.com" subject="Hello to you!"}

<a href="mailto:me@example.com?subject=Hello%20to%20you%21" >me@example.com</a>

 

{mailto address="me@example.com" cc="you@example.com,they@example.com"}

<a href="mailto:me@example.com?cc=you@example.com%2Cthey@example.com" >me@example.

 

{mailto address="me@example.com" extra='class="email"'}

<a href="mailto:me@example.com" class="email">me@example.com</a>

 

{mailto address="me@example.com" encode="javascript_charcode"}

<script type="text/javascript" language="javascript">

<!--

{document.write(String.fromCharCode(60,97, ... snipped 60,47,97,62))}

//-->

</script>

 

 

See also escape, {textformat} and obfuscating email addresses.

 

{math}

{math} allows the template designer to do math equations in the template.

 

Any numeric template variables may be used in the equations, and the result is printed in place of the tag.
 

The variables used in the equation are passed as parameters, which can be template variables or static values.
 

• +, -, /, *, abs, ceil, cos, exp, floor, log, log10, max, min, pi, pow, rand, round, sin, sqrt, srans and tan are all valid operators. Check the PHP documentation for further information on these math [http://php.net/ eval] functions.

 

If you supply the attribute, the output of the {math} function will be assigned to this template variable instead of being output to the template.
 

Technical Note

{math} is an expensive function in performance due to its use of the php eval() [http:// php.net/eval] function. Doing the math in PHP is much more efficient, so whenever possible do the math calculations in the script and assign() the results to the template. Definitely avoid repetitive {math} function calls, eg within {section} loops.

 

 

Attribute Name

Type

Required

Default

Description

equation

string

Yes

n/a

The equation to execute

format

string

No

n/a

The format of the result (sprintf)

var

numeric

Yes

n/a

Equation variable value

assign

string

No

n/a

Template variable the output will be assigned to

[var ...]

numeric

Yes

n/a

Equation variable value

 

Example 8.21. {math}

Example a:

 

{* $height=4, $width=5 *}

 

{math equation="x + y" x=$height y=$width}

 

The above example will output:

 

9

 

Example b:

 

{* $row_height = 10, $row_width = 20, #col_div# = 2, assigned in template *}

 

{math equation="height * width / division" height=$row_height

width=$row_width division=#col_div#}

 

The above example will output:

 

100

 

Example c:

 

{* you can use parenthesis *}

 

{math equation="(( x + y ) / z )" x=2 y=10 z=2}

 

The above example will output:

 

6

 

Example d:

 

{* you can supply a format parameter in sprintf format *}

 

{math equation="x + y" x=4.4444 y=5.0000 format="%.2f"}

 

The above example will output:

 

9.44

 

{textformat}

{textformat} is a block function used to format text. It basically cleans up spaces and special characters, and formats paragraphs by wrapping at a boundary and indenting lines.

 

You can set the parameters explicitly, or use a preset style. Currently “email” is the only available style.

 

 

Attribute Name

Type

Required

Default

Description

style

string

No

n/a

Preset style

indent

number

No

0

The number of chars to indent every line

indent_first

number

No

0

The number of chars to indent the first line

indent_char

string

No

(single space)

The character (or string of chars) to indent with

wrap

number

No

80

How many characters to wrap each line to

wrap_char

string

No

\n

The character (or string of chars) to break each line with

wrap_cut

boolean

No

 

If TRUE, wrap will break the line  at the exact character instead of at a word boundary

assign

string

No

n/a

The template variable the output will be assigned to

{textformat wrap=40}

 

This is foo. This is foo. This is foo. This is foo.

ExaTmhpisle i8s.22f.o{ot.extformat}

This is foo.

 

Custom Functions

 

This is fboaor. This is foo. This is foo. This is foo. This is foo. This is foo.

bar foo bar foo foo. This is bar.

{textformat wrap=40 indent=4} bar foo bar foo foo.

The babaorvefeoxaombbplaerwifflloooutpfuot:o.fboaor. foo bar foo

Tfhoios.

ibsarfofo.o bar foo foo. bar foo bar

bTahrisfoios bfaoro.foo foo.

fboaor foo.bbaarffooo barffooo foo. bar foo

Tbhairsfioso foo.

bar foo bar foo foo.

bTahrisfoios bfaoro.foo foo.

This is foo.

{T/htiesxtifsorfmoaot.}

This is fboaor. This is foo. This is foo. This is foo. This is foo. This

ibsarfofo.o bar foo foo.

bar foo bar foo foo.

Tbhairsfioso bar.foo foo.

The babaorvefeoxaombplaerwiflloooutput:

foo.

{btaerxtffoormbatr wfroaop=f4o0o.inbdaerntf=o4o ibnadrenfto_ofirst=4}

bar foo bar foo foo.

fboaor.fboarbfaoofboar fooffooo. bar foo

Tbhairsfioso foo.

bar foo bar foo foo.

bTahrisfoios bfaoro.foo foo.

bar foo bar foo foo. bar foo bar This is foo.

{T/htiesxtifsorfmoaot.}

This is foo.

This is foo.

This is foo. This is foo. This

ishifooi.s This is

Tbhairs. foo.

is foo. This is foo.

bar foo bar foo foo.

Tbhairsfioso bar.foo foo.

The babaorvefeoxaombplaerwiflloooutput:

foo.

{btaerxtffoormbatr

sftoyolef=o"oe.mabialr"}foo bar

bar foo bar foo foo.

fboaor foo.bbaarffooo barffooo foo. bar

Tfhoiosbiasr foo.foo. bar foo bar foo

bTahrisfoios bfaoro.foo foo.

fboaor.fboarbfaoofboar fooffooo. bar foo Tbhairsfioso foo.

This is foo.

{T/htiesxtifsorfmoaot.}

This is foo.

 

This is fboaor. This is foo. This is foo. This is foo. This is foo. This is foo.

bar foo bar foo foo.

Tbhairsfioso bar.foo foo.

bar foo bar foo foo.

The babaorvefeoxaombbplaerwifflloooutpfuot:o.fboaor. foo bar foo foo. bar foo bar foo foo. bar foo bar foo fboaor.fbooar foofboaor. foo foo. bar foo bar foo foo. bar foo bar foo fboaor.foo bar foo     foo.

bar foo bar foo foo.

 

{/textformat}

Custom Functions

 

See also {strip} and wordwrap.

 

 

Chapter 9. Config Files

Config files are handy for designers to manage global template variables from one file. One example is template colors. Normally if you wanted to change the color scheme of an application, you would have to go through each and every template file and change the colors. With a config file, the colors can be kept in one place, and only one file needs to be updated.

 

Example 9.1. Example of config file syntax

 

 

# global variables pageTitle = "Main Menu" bodyBgColor = #000000

tableBgColor = #000000 rowBgColor = #00ff00

 

[Customer]

pageTitle = "Customer Info"

 

[Login]

pageTitle = "Login" focus = "username"

Intro = """This is a value that spans more than one line. you must enclose it in triple quotes."""

 

# hidden section [.Database] host=my.example.com db=ADDRESSBOOK

user=php-user pass=foobar

 

 

 

Values of config file variables can be in quotes, but not necessary. You can use either single or double quotes. If you have a value that spans more than one line, enclose the entire value with triple quotes ("""). You can put comments into config files by any syntax that is not a valid config file syntax. We recommend using a # (hash) at the beginning of the line.

The example config file above has two sections. Section names are enclosed in [brackets]. Section names can be arbitrary strings not containing [ or ] symbols. The four variables at the top are global variables, or variables not within a section. These variables are always loaded from the config file. If a particular section is loaded, then the global variables and the variables from that section are also loaded. If a variable exists both as a global and in a section, the section variable is used. If you name two variables the same within a section, the last one will be used unless is disabled.

 

Config files are loaded into templates with the built-in template function {config_load} or the API

config_load() function.

You can hide variables or entire sections by prepending the variable name or section name with a period eg [.hidden]. This is useful if your application reads the config files and gets sensitive data from them

Config Files

 

that the template engine does not need. If you have third parties doing template editing, you can be certain that they cannot read sensitive data from the config file by loading it into the template.

 

See also {config_load}, , get_config_vars(), clear_config()

and config_load()

 

Chapter 10. Debugging Console

There is a debugging console included with Smarty. The console informs you of all the included templates, assigned variables and config file variables for the current invocation of the template. A template file named debug.tpl is included with the distribution of Smarty which controls the formatting of the console.

 

Set to TRUE in Smarty, and if needed set to the template resource path to debug.tpl (this is in SMARTY_DIR by default). When you load the page, a Javascript console window will pop up and give you the names of all the included templates and assigned variables for the current page.

 

To see the available variables for a particular template, see the {debug} template function. To disable the  debugging console, set to FALSE. You can also temporarily turn on the debugging console by putting SMARTY_DEBUG in the URL if you enable this option with .

Technical Note

The debugging console does not work when you use the fetch() API, only when using display(). It is a set of javascript statements added to the very bottom of the generated template. If you do not like javascript, you can edit the debug.tpl template to format the output however you like. Debug data is not cached and debug.tpl info is not included in the output of the debug console.

Note

The load times of each template and config file are in seconds, or fractions thereof.

 

See also troubleshooting.

 

Part III. Smarty For Programmers

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

Table of Contents

Constants 165
SMARTY_DIR 165

Smarty Class Variables 166
$template_dir 166

$compile_dir 166

$config_dir 166

$plugins_dir 167

$debugging 167

$debug_tpl 168

$debugging_ctrl 168

$auto_literal 168

$autoload_filters 168

$compile_check 169

$force_compile 169

$caching 169

$cache_id 170

$cache_dir 170

$cache_lifetime 170

$cache_handler_func 170

$cache_modified_check 171

$config_overwrite 171

$config_booleanize 171

$config_read_hidden 172

$config_fix_newlines 172

$default_template_handler_func 172

$php_handling 172

$trusted_dir 172

$left_delimiter 172

$right_delimiter 172

$compiler_class 173

$request_vars_order 173

$request_use_auto_globals 173

$compile_id 173

$use_sub_dirs 174

$default_modifiers 174

$default_resource_type 174

Smarty Class Methods() 175
append() 176

appendByRef() 177

assign() 178

assignByRef() 180

clearAllAssign() 181

clearAllCache() 182

clearAssign() 183

clearCache() 184

clearCompiledTemplate() 185

clearConfig() 186

compileAllConfig() 187

compileAllTemplates() 188

configLoad() 189

createData() 190

createTemplate() 191

disableSecurity() 193

display() 194

enableSecurity() 196

fetch() 197

getConfigVars() 199

getRegisteredObject() 200

getTags() 201

getTemplateVars() 202

isCached() 203

loadFilter() 205

registerFilter() 206

registerPlugin() 207

registerObject() 210

registerResource() 211

templateExists() 212

unregisterFilter() 213

unregisterPlugin 214

unregisterObject() 215

unregisterResource() 216

testInstall() 217

Caching 218
Setting Up Caching 218

Multiple  Caches Per Page 220

Cache Groups 222

Controlling Cacheability of Plugins' Output 223

Advanced Features 226
Security 226

Changing  settings by template 228

Template Inheritance 229

Streams 231

Objects 232

Static Classes 233

Prefilters 234

Postfilters 235

Output Filters 235

Cache Handler Function 236

Resources 238

Templates from $template_dir 238

Templates  from any directory 238

Templates from strings 239

Template inheritance defined by PHP script 240

Templates  from other sources 240

Default template handler function 243

Extending  Smarty With Plugins 244
How Plugins Work 244

Naming Conventions 244

Writing Plugins 245

Template Functions 245

Modifiers 247

Block Functions 249

Compiler Functions 251

Prefilters/Postfilters 252

Output Filters 253

Resources 254

Inserts 256

SMARTY_DIR

This is the full system path to the location of the Smarty class files. If this is not defined in your script, then Smarty will attempt to determine the appropriate value automatically. If defined, the path must end with a trailing slash/.

 

Example 11.1. SMARTY_DIR

 

 

<?php

// set path to Smarty directory *nix style define('SMARTY_DIR', '/usr/local/lib/php/Smarty-v.e.r/libs/');

 

// path to Smarty windows style

define('SMARTY_DIR', 'c:/webroot/libs/Smarty-v.e.r/libs/');

 

// include the smarty class, note 'S' is upper case require_once(SMARTY_DIR . 'Smarty.class.php');

?>

 

 

 

See also and

 

These are all of the available Smarty class variables. You can access them directly, or use the corresponding setter/getter methods.

Note

All class variables have magic setter/getter methods available. setter/getter methods are camelCaseFormat,  unlike  the  variable  itself.  So  for  example,   you   can   set   and   get the

$smarty->template_dir variable with $smarty->setTemplateDir($dir) and $dir = $smarty-

>getTemplateDir() respectively.

Note

See Changing settings by template section for how to change Smarty class variables for individual templates.

$template_dir

This is the name of the default template directory. If you do not supply a resource type when including files, they will be found here. By default this is ./templates, meaning that Smarty will look for the templates/ directory in the same directory as the executing php script.

Technical Note

It is not recommended to put this directory under the web server document root.

$compile_dir

This is the name of the directory where compiled templates are located. By default this is ./ templates_c, meaning that Smarty will look for the templates_c/ directory in the same directory as the executing php script. This directory must be writeable by the web server, see install for more info.

Technical Note

This setting must be either a relative or absolute path. include_path is not used for writing files.

Technical Note

It is not recommended to put this directory under the web server document root.

 

See also and .

$config_dir

This is the directory used to store config files used in the templates. Default is ./configs, meaning that Smarty will look for the configs/ directory in the same directory as the executing php script.

Technical Note

It is not recommended to put this directory under the web server document root.

 

$plugins_dir

This is the directory or directories where Smarty will look for the plugins that it needs. Default is plugins/ under the SMARTY_DIR. If you supply a relative path, Smarty will first look under the SMARTY_DIR, then relative to the current working directory, then relative to the PHP include_path. If is an array of directories, Smarty will search for your plugin in each plugin directory

in the order they are given.

 

Technical Note

For best performance, do not setup your to have to use the PHP include path. Use an absolute pathname, or a path relative to SMARTY_DIR or the current working directory.

 

Example 12.1. Appending a local plugin dir

 

 

<?php

 

$smarty->plugins_dir[] = 'includes/my_smarty_plugins';

 

?>

 

 

 

 

Example 12.2. Multiple $plugins_dir

 

 

<?php

 

$smarty->plugins_dir = array(

'plugins', // the default under SMARTY_DIR '/path/to/shared/plugins', '../../includes/my/plugins'

);

 

?>

 

 

 

 

$debugging

This enables the debugging console. The console is a javascript popup window that informs you of the included templates, variables assigned from php and config file variables for the current script. It does not show variables assigned within a template with the {assign} function.

The console can also be enabled from the url with . See also {debug}, , and .

 

$debug_tpl

This is the name of the template file used for the debugging console. By default, it is named debug.tpl

and is located in the SMARTY_DIR.

See also and the debugging console section.

$debugging_ctrl

This allows alternate ways to enable debugging. NONE means no alternate methods are allowed. URL means when the keyword SMARTY_DEBUG is found in the QUERY_STRING, debugging is enabled for that invocation of the script. If is TRUE, this value is ignored.

 

Example 12.3. $debugging_ctrl on localhost

 

 

 

<?php

// shows debug console only on localhost ie

// http://localhost/script.php?foo=bar&SMARTY_DEBUG

$smarty->debugging = false; // the default

$smarty->debugging_ctrl = ($_SERVER['SERVER_NAME'] == 'localhost') ? 'URL' : 'NONE

?>

 

 

See also debugging console section and .

$auto_literal

The Smarty delimiter tags { and } will be ignored so long as they are surrounded by white space. This behavior can be disabled by setting auto_literal to false.

 

 

 

<?php

$smarty->auto_literal = false;

?>

 

 

 

See also Escaping Smarty Parsing,

$autoload_filters

If there are some filters that you wish to load on every template invocation, you can specify them using this variable and Smarty will automatically load them for you. The variable is an associative array where keys are filter types and values are arrays of the filter names. For example:

 

 

 

<?php

$smarty->autoload_filters = array('pre' => array('trim', 'stamp'),

 

 

'output' => array('convert'));

?>

 

 

 

See also registerFilter() and loadFilter()

$compile_check

Upon each invocation of the PHP application, Smarty tests to see if the current template has changed (different time stamp) since the last time it was compiled. If it has changed, it recompiles that template. If the template has not been compiled, it will compile regardless of this setting. By default this variable is set to TRUE.

Once an application is put into production (ie the templates won't be changing), the compile check step is no longer needed. Be sure to set to FALSE for maximal performance. Note that if you change this to FALSE and a template file is changed, you will *not* see the change since the template will not get recompiled. If is enabled and is enabled, then the cache files will get regenerated if an involved template file or config file was updated. See and clear_compiled_tpl() .

$force_compile

This forces Smarty to (re)compile templates on every invocation. This setting overrides

. By default this is FALSE. This is handy for development and debugging. It should never be used in a production environment. If is enabled, the cache file(s) will be regenerated every time.

$caching

This tells Smarty whether or not to cache the output of the templates to the . By default this is set to the constant Smarty::CACHING_OFF. If your templates consistently generate the same content, it is advisable to turn on , as this may result in significant performance gains.

You can also have multiple caches for the same template.

 

A constant value of Smarty::CACHING_LIFETIME_CURRENT or Smarty::CACHING_LIFETIME_SAVED enables caching.
A  value  of  Smarty::CACHING_LIFETIME_CURRENT  tells  Smarty  to  use  the  current    variable to determine if the cache has expired.
A value of Smarty::CACHING_LIFETIME_SAVED tells Smarty to use the
value at the time the cache was generated. This way you can set the just before fetching the template to have granular control over when that particular cache expires. See also isCached().

If is enabled, the cached content will be regenerated if any of the templates or config files that are part of this cache are changed.
If is enabled, the cached content will always be regenerated.
 

See also , , ,

, is_cached() and the caching section.

 

$cache_id

Persistent cache_id identifier. As an alternative to passing the same to each and every function call, you can set this and it will be used implicitly thereafter.

With a you can have multiple cache files for a single call to display() or fetch() depending for example from different content of the same template. See the caching section for more information.

$cache_dir

This is the name of the directory where template caches are stored. By default this is ./cache, meaning that Smarty will look for the cache/ directory in the same directory as the executing php script. This directory must be writeable by the web server, see install for more info.

You can also use your own custom cache handler function to control cache files, which will ignore this setting. See also .

Technical Note

This setting must be either a relative or absolute path. include_path is not used for writing files.

Technical Note

It is not recommended to put this directory under the web server document root.

See  also , , , , and the caching section.

$cache_lifetime

This is the length of time in seconds that a template cache is valid. Once this time has expired, the cache will be regenerated.

to have any purpose.
A value of -1 will force the cache to never expire.
A value of 0 will cause the cache to always regenerate (good for testing only, to disable caching a more efficient method is to set = SMARTY_CACHING_OFF).
If you want to give certain templates their own cache lifetime, you could do this by setting
= SMARTY_CACHING_LIFETIME_SAVED, then set to a unique value just before calling display() or fetch().

If is enabled, the cache files will be regenerated every time, effectively disabling caching. You can clear all the cache files with the clear_all_cache() function, or individual cache files (or groups) with the clear_cache() function.

$cache_handler_func

You can supply a custom function to handle cache files instead of using the built-in method using the

. See the custom cache handler function section for more details.

 

$cache_modified_check

If set to TRUE, Smarty will respect the If-Modified-Since header sent from the client. If the cached file timestamp has not changed since the last visit, then a '304: Not Modified' header will be sent instead of the content. This works only on cached content without {insert} tags.

See also , , , and the caching section.

 

$config_overwrite

If set to TRUE, the default then variables read in from config files will overwrite each other. Otherwise, the variables will be pushed onto an array. This is helpful if you want to store arrays of data in config files, just list each element multiple times.

 

Example 12.4. Array of config #variables#

This examples uses {cycle} to output a table with alternating red/green/blue row colors with

= FALSE.

 

The config file.

 

 

 

# row colors rowColors = #FF0000 rowColors = #00FF00 rowColors = #0000FF

 

 

 

The template with a {section} loop.

 

 

<table>

{section name=r loop=$rows}

<tr bgcolor="{cycle values=#rowColors#}">

<td> ....etc. </td>

</tr>

{/section}

</table>

 

 

 

See also {config_load}, get_config_vars(), clear_config(), config_load() and the config files section.

$config_booleanize

If set to TRUE, config files values of on/true/yes and off/false/no get converted to boolean values automatically. This way you can use the values in the template like so: {if #foobar#}. {/

if}. If foobar was on, true or yes, the {if} statement will execute. Defaults to TRUE.

 

$config_read_hidden

If set to TRUE, hidden sections ie section names beginning with a .period in config files can be read from templates. Typically you would leave this FALSE, that way you can store sensitive data in the config files such as database parameters and not worry about the template loading them. FALSE by default.

$config_fix_newlines

If set to TRUE, mac and dos newlines ie '\r' and '\r\n' in config files are converted to '\n' when they are parsed. Default is TRUE.

$default_template_handler_func

This function is called when a template cannot be obtained from its resource.

$php_handling

This tells Smarty how to handle PHP code embedded in the templates. There are four possible settings, the default being Smarty::PHP_PASSTHRU. Note that this does NOT affect php code within {php}

{/php} tags in the template.

Smarty::PHP_PASSTHRU - Smarty echos tags as-is.
Smarty::PHP_QUOTE - Smarty quotes the tags as html entities.
Smarty::PHP_REMOVE - Smarty removes the tags from the templates.
Smarty::PHP_ALLOW - Smarty will execute the tags as PHP code.
Note

Embedding PHP code into templates is highly discouraged. Use custom functions or modifiers instead.

$trusted_dir

is only for use when security is enabled. This is an array of all directories that are considered trusted. Trusted directories are where you keep php scripts that are executed directly from the templates with {include_php}.

$left_delimiter

This is the left delimiter used by the template language. Default is {. See also and escaping smarty parsing .

$right_delimiter

This is the right delimiter used by the template language. Default is }.

 

See also and escaping smarty parsing.

$compiler_class

Specifies the name of the compiler class that Smarty will use to compile the templates. The default is 'Smarty_Compiler'. For advanced users only.

$request_vars_order

The order in which request variables are registered, similar to variables_order in php.ini See also and .

$request_use_auto_globals

Specifies  if  Smarty  should  use  PHP's  $HTTP_*_VARS[] when  FALSE or  $_*[] when TRUE

which  is  the  default  value.  This  affects  templates  that  make  use  of  {$smarty.request.*},

{$smarty.get.*} etc.

Caution

If you set $request_use_auto_globals to true, has no effect but PHP's configuration value gpc_order is used.

$compile_id

Persistant compile identifier. As an alternative to passing the same to each and every function call, you can set this and it will be used implicitly thereafter.

With a you can work around the limitation that you cannot use the same

for different . If you set a distinct for each then Smarty can tell the compiled templates apart by their .

If you have for example a prefilter that localizes your templates (that is: translates language dependend parts) at compile time, then you could use the current language as and you will get a set of compiled templates for each language you use.

Another application would be to use the same compile directory across multiple domains / multiple virtual hosts.

 

Example 12.5. $compile_id in a virtual host environment

 

 

<?php

 

$smarty->compile_id = $_SERVER['SERVER_NAME'];

$smarty->compile_dir = '/path/to/shared_compile_dir';

 

?>

 

$use_sub_dirs

Smarty will create subdirectories under the compiled templates and cache directories if

is set to TRUE, default is FALSE. In an environment where there are potentially tens of thousands of files created, this may help the filesystem speed. On the other hand, some environments do not allow PHP processes to create directories, so this must be disabled which is the default.

 

Sub directories are more efficient, so use them if you can. Theoretically you get much better perfomance on a filesystem with 10 directories each having 100 files, than with 1 directory having 1000 files. This was certainly the case with Solaris 7 (UFS)... with newer filesystems such as ext3 and especially reiserfs, the difference is almost nothing.

Technical Note

$use_sub_dirs=true doesn't work with safe_mode=On [http://php.net/features.safe- mode], that's why it's switchable and why it's off by default.
 

$use_sub_dirs=true on Windows can cause problems.
Safe_mode is being deprecated in PHP6.
 

See also , , and .

$default_modifiers

This is an array of modifiers to implicitly apply to every variable in a template. For example, to HTML- escape every variable by default, use array('escape:"htmlall"'). To make a variable exempt from default modifiers, pass the special smarty modifier with a parameter value of nodefaults modifier to it, such as {$var|smarty:nodefaults}.

$default_resource_type

This tells smarty what resource type to use implicitly. The default value is file, meaning that $smarty-

>display('index.tpl') and $smarty->display('file:index.tpl') are identical in meaning. See the resource chapter for more details.

 

 

Chapter 13. Smarty Class Methods()

Note

See Changing settings by template section for how to use the functions for individual templates.

 

Name

 

 

append() — append an element to an assigned array

 

Description

void append(mixed var);

 

 

void append(string varname,

mixed var, bool merge);

If you append to a string value, it is converted to an array value and then appended to. You can explicitly pass name/value pairs, or associative arrays containing the name/value pairs. If you pass the optional third parameter of TRUE, the value will be merged with the current array instead of appended.

Technical Note

The parameter respects array keys, so if you merge two numerically indexed arrays, they may overwrite each other or result in non-sequential keys. This is unlike the PHP array_merge() [http://php.net/array_merge] function which wipes out numerical keys and renumbers them.

 

Example 13.1. append

 

 

<?php

// This is effectively the same as assign()

$smarty->append('foo', 'Fred');

// After this line, foo will now be seen as an array in the template

$smarty->append('foo', 'Albert');

 

$array = array(1 => 'one', 2 => 'two');

$smarty->append('X', $array);

$array2 = array(3 => 'three', 4 => 'four');

// The following line will add a second element to the X array

$smarty->append('X', $array2);

 

// passing an associative array

$smarty->append(array('city' => 'Lincoln', 'state' => 'Nebraska'));

?>

 

 

 

See also appendByRef(), assign() and getTemplateVars()

 

Name

 

 

appendByRef() — append values by reference

 

Description

void appendByRef(string varname,

mixed var, bool merge);

This is used to append() values to the templates by reference.

Technical Note

With the introduction of PHP5, appendByRef() is not necessary for most intents and purposes. appendByRef() is useful if you want a PHP array index value to be affected by its reassignment from a template. Assigned object properties behave this way by default.

Technical Note

The parameter respects array keys, so if you merge two numerically indexed arrays, they may overwrite each other or result in non-sequential keys. This is unlike the PHP array_merge() [http://php.net/array_merge] function which wipes out numerical keys and renumbers them.

 

Example 13.2. appendByRef

 

 

<?php

// appending name/value pairs

$smarty->appendByRef('Name', $myname);

$smarty->appendByRef('Address', $address);

?>

 

 

 

See also append(), assign() and getTemplateVars().

 

Name

 

 

assign() — assign variables/objects to the templates

 

Description

void assign(mixed var);

 

void assign(string varname,

mixed var);

You can explicitly pass name/value pairs, or associative arrays containing the name/value pairs.

Note

When you assign/register objects to templates, be sure that all properties and methods accessed from the template are for presentation purposes only. It is very easy to inject application logic through objects, and this leads to poor designs that are difficult to manage. See the Best Practices section of the Smarty website.

 

Example 13.3. assign()

 

 

<?php

// passing name/value pairs

$smarty->assign('Name', 'Fred');

$smarty->assign('Address', $address);

 

// passing an associative array

$smarty->assign(array('city' => 'Lincoln', 'state' => 'Nebraska'));

 

// passing an array

$myArray = array('no' => 10, 'label' => 'Peanuts');

$smarty->assign('foo',$myArray);

 

// passing a row from a database (eg adodb)

$sql = 'select id, name, email from contacts where contact ='.$id;

$smarty->assign('contact', $db->getRow($sql));

?>

 

These are accessed in the template with

 

 

{* note the vars are case sensitive like php *}

{$Name}

{$Address}

{$city}

{$state}

 

{$foo.no}, {$foo.label}

{$contact.id}, {$contact.name},{$contact.email}

 

To access more complex array assignments see {foreach} and {section}

See also assignByRef(), getTemplateVars(), clearAssign(), append() and {assign}

 

Name

 

 

assignByRef() — assign values by reference

 

Description

void assignByRef(string varname,

mixed var);

 

This is used to assign() values to the templates by reference.

Technical Note

With the introduction of PHP5, assignByRef() is not necessary for most intents and purposes. assignByRef() is useful if you want a PHP array index value to be affected by its reassignment from a template. Assigned object properties behave this way by default.

 

Example 13.4. assignByRef()

 

 

<?php

// passing name/value pairs

$smarty->assignByRef('Name', $myname);

$smarty->assignByRef('Address', $address);

?>

 

 

 

See also assign(), clearAllAssign(), append(), {assign} and getTemplateVars().

 

Name

 

 

clearAllAssign() — clears the values of all assigned variables

 

Description

void clearAllAssign();

 

Example 13.5. clearAllAssign()

 

 

<?php

// passing name/value pairs

$smarty->assign('Name', 'Fred');

$smarty->assign('Address', $address);

 

// will output above

print_r( $smarty->getTemplateVars() );

 

// clear all assigned variables

$smarty->clearAllAssign();

 

// will output nothing

print_r( $smarty->getTemplateVars() );

 

?>

 

 

 

See also clearAssign(), clearConfig(), getTemplateVars(), assign() and append()

 

Name

 

 

clearAllCache() — clears the entire template cache

 

Description

void clearAllCache(int expire_time);

 

As an optional parameter, you can supply a minimum age in seconds the cache files must be before they will get cleared.

 

Example 13.6. clearAllCache

 

 

<?php

// clear the entire cache

$smarty->cache->clearAll();

 

// clears all files over one hour old

$smarty->cache->clearAll(3600);

?>

 

 

 

See also clearCache(), isCached() and the caching page.

 

Name

 

 

clearAssign() — clears the value of an assigned variable

 

Description

void clearAssign(mixed var); This can be a single value, or an array of values. Example 13.7. clearAssign()

 

<?php

// clear a single variable

$smarty->clearAssign('Name');

 

// clears multiple variables

$smarty->clearAssign(array('Name', 'Address', 'Zip'));

?>

 

 

 

See also clearAllAssign(), clearConfig(), getTemplateVars(), assign() and

append()

 

Name

 

 

clearCache() — clears the cache for a specific template

 

Description

void clearCache(string template,

string cache_id, string compile_id, int expire_time);

If you have multiple caches for a template, you can clear a specific cache by supplying the as the second parameter.
 

You can also pass a as a third parameter. You can group templates together so they can be removed as a group, see the caching section for more information.
 

As an optional fourth parameter, you can supply a minimum age in seconds the cache file must be before it will get cleared.
 

Example 13.8. clearCache()

 

 

<?php

// clear the cache for a template

$smarty->cache->clear('index.tpl');

 

// clear the cache for a particular cache id in an multiple-cache template

$smarty->cache->clear('index.tpl', 'MY_CACHE_ID');

?>

 

 

 

See also clearAllCache() and caching section.

 

Name

 

 

clearCompiledTemplate() — clears the compiled version of the specified template resource

 

Description

void clearCompiledTemplate(string tpl_file,

string compile_id, int exp_time);

This clears the compiled version of the specified template resource, or all compiled template files if one is not specified. If you pass a only the compiled template for this specific is cleared. If you pass an exp_time, then only compiled templates older than seconds are cleared, by default all compiled templates are cleared regardless of their age. This function is for advanced use only, not normally needed.

 

Example 13.9. clearCompiledTemplate()

 

 

<?php

// clear a specific template resource

$smarty->clearCompiledTemplate('index.tpl');

 

// clear entire compile directory

$smarty->clearCompiledTemplate();

?>

 

 

 

See also clearCache().

 

Name

 

 

clearConfig() — clears assigned config variables

 

Description

void clearConfig(string var);

 

This clears all assigned config variables. If a variable name is supplied, only that variable is cleared.

 

Example 13.10. clearConfig()

 

 

<?php

// clear all assigned config variables.

$smarty->clearConfig();

 

// clear one variable

$smarty->clearConfig('foobar');

?>

 

 

 

See  also getConfigVars(), config variables, config files, {config_load}, configLoad() and clearAssign().

 

Name

 

 

compileAllConfig() — compiles all known config files

 

Description

string compileAllConfig(string extension,

boolean force, integer timelimit, integer maxerror);

This function compiles config files found in the $config_dir folder. It uses the following parameters:

is an optional string which defines the file extention for the config files. The default is ".conf".
 

is an optional boolean which controls if only modified (false) or all (true) config files shall be compiled. The default is "false".
 

is an optional integer to set a runtime limit in seconds for the compilation process. The default is no limit.
 

isanoptionalintegertosetanerrorlimit.Ifmoreconfigfilesfailedtocompilethefunction will be aborted. The default is no limit.
Note

This function may not create desired results in all configurations. Use is on own risk.

 

Example 13.11. compileAllTemplates()

 

 

<?php include('Smarty.class.php');

$smarty = new Smarty;

 

// force compilation of all config files

$smarty->compileAllConfig('.config',true);

 

?>

 

Name

 

 

compileAllTemplates() — compiles all known templates

 

Description

string compileAllTemplates(string extension,

boolean force, integer timelimit, integer maxerror);

This function compiles template files found in the $template_dir folder. It uses the following parameters:

 

is an optional string which defines the file extention for the template files. The default is ".tpl".
 

is an optional boolean which controls if only modified (false) or all (true) templates shall be compiled. The default is "false".
 

is an optional integer to set a runtime limit in seconds for the compilation process. The default is no limit.
 

is an optional integer to set an error limit. If more templates failed to compile thefunction will be aborted. The default is no limit.
Note

This function may not create desired results in all configurations. Use is on own risk.

 

Note

If any template requires registered plugins, filters or objects you must register all of them before running this function.

Note

If you are using template inheritance this function will create compiled files of parent templates which will never be used.

 

Example 13.12. compileAllTemplates()

 

 

<?php include('Smarty.class.php');

$smarty = new Smarty;

 

// force compilation of all template files

$smarty->compileAllTemplates('.tpl',true);

 

?>

 

Name

 

 

configLoad() — loads config file data and assigns it to the template

 

Description

void configLoad(string file,

string section);

 

This loads config file data and assigns it to the template. This works identically to the template

{config_load} function.

Technical Note

As  of  Smarty  2.4.0,  assigned  template  variables  are  kept  across  invocations  of fetch()

and  display().  Config  vars  loaded  from  configLoad() are always global in scope.

Config files are also compiled for faster execution, and respect the and settings.

 

Example 13.13. configLoad()

 

 

<?php

// load config variables and assign them

$smarty->configLoad('my.conf');

 

// load a section

$smarty->configLoad('my.conf', 'foobar');

?>

 

 

 

See also {config_load}, getConfigVars(), clearConfig(), and config variables

 

Name

 

 

createData() — creates a data object

 

Description

string createData(object parent);

 

 

string createData();

 

This creates a data object which will hold assigned variables. It uses the following parameters:

 

isanoptionalparameter.ItisanuplinktothemainSmartyobject,aanotheruser-createddata objectortouser-createdtemplateobject.Theseobjectscanbechained.Templatescanaccessvariables assigned to any of the objects in it's parent chain.
 

Data objects are used to create scopes for assigned variables. They can be used to have controll which variables are seen by which templates.

 

Example 13.14. createData()

 

 

<?php include('Smarty.class.php');

$smarty = new Smarty;

 

// create data object with its private variable scope

$data = $smarty->createData();

 

// assign variable to data scope

$data->assign('foo','bar');

 

// create template object which will use variables from data object

$tpl = $smarty->createTemplate('index.tpl',$data);

 

// display the template

$tpl->display();

?>

 

 

 

See also display(), and createTemplate(),

 

Name

 

 

createTemplate() — returns a template object

 

Description

string createTemplate(string template,

object parent);

 

 

string createTemplate(string template,

array data);

 

 

string createTemplate(string template,

string cache_id, string compile_id, object parent);

 

 

string createTemplate(string template,

string cache_id, string compile_id, array data);

 

This creates a template object which later can be rendered by the display or fetch method. It uses the following parameters:

 

must be a valid template resource type and path.
 

variable once instead of passing this to each call to this function. It is used in the event that you want to cache different content of the same template, such as pages for displaying different products. See also the caching section for more information.
 

variable once instead of passing this to each call to this function. It is used in the event that you want to compile different versions of the same template, such as having separate templates compiled for different languages.
 

is an optional parameter. It is an uplink to the main Smarty object, a user-created data object or to another user-created template object. These objects can be chained. The template can accessonly variables assigned to any of the objects in the parent chain.
 

is an optional parameter. It is an associative array containing the name/value pairs of variables which get assigned to the object.
 

Example 13.15. createTemplate()

 

 

<?php include('Smarty.class.php');

$smarty = new Smarty;

 

// create template object with its private variable scope

$tpl = $smarty->createTemplate('index.tpl');

 

// assign variable to template scope

$tpl->assign('foo','bar');

 

// display the template

$tpl->display();

?>

 

 

 

See also display(), and templateExists().

 

Name

 

 

disableSecurity() — disables template security

 

Description

string disableSecurity();

 

This disables securty checking on templates. See also enableSecurity(), and Security.

 

Name

 

 

display() — displays the template

 

Description

void display(string template,

string cache_id, string compile_id);

 

This displays the template unlike fetch(). Supply a valid template resource type and path. As an optional second parameter, you can pass a , see the caching section for more information.

 

As an optional third parameter, you can pass a . This is in the event that you want to compile different versions of the same template, such as having separate templates compiled for different languages. Another use for is when you use more than one but only one . Set a separate for each , otherwise templates of the same name will overwrite each other. You can also set the variable once instead of passing this to each call to this function.

 

Example 13.16. display()

 

 

<?php include(SMARTY_DIR.'Smarty.class.php');

$smarty = new Smarty();

$smarty->setCaching(true);

 

// only do db calls if cache doesn't exist if(!$smarty->isCached('index.tpl')) {

 

// dummy up some data

$address = '245 N 50th';

$db_data = array(

'City' => 'Lincoln', 'State' => 'Nebraska', 'Zip' => '68502'

);

 

$smarty->assign('Name', 'Fred');

$smarty->assign('Address', $address);

$smarty->assign('data', $db_data);

 

}

 

// display the output

$smarty->display('index.tpl');

?>

 

Example 13.17. Other display() template resource examples

Use the syntax for template resources to display files outside of the directory.

 

 

 

<?php

// absolute filepath

$smarty->display('/usr/local/include/templates/header.tpl');

 

// absolute filepath (same thing)

$smarty->display('file:/usr/local/include/templates/header.tpl');

 

// windows absolute filepath (MUST use "file:" prefix)

$smarty->display('file:C:/www/pub/templates/header.tpl');

 

// include from template resource named "db"

$smarty->display('db:header.tpl');

?>

 

 

 

See also fetch() and templateExists().

 

Name

 

 

enableSecurity() — enables template security

 

Description

string enableSecurity(string securityclass);

 

 

string enableSecurity(object securityobject);

 

 

string enableSecurity();

 

This enables securty checking on templates. It uses the following parameters:

 

is an optional parameter. It's the name of the class with defines the security policy parameters.
 

is an optional parameter. It's the object with defines the security policy parameters.
 

For the details how to setup a security policy see the Security section. See also disableSecurity(), and Security.

 

Name

 

 

fetch() — returns the template output

 

Description

string fetch(string template,

string cache_id, string $compile_id);

This returns the template output instead of displaying it. Supply a valid template resource type and path. As an optional second parameter, you can pass a , see the caching section for more information.

As an optional third parameter, you can pass a . This is in the event that you want to compile different versions of the same template, such as having separate templates compiled for different languages. Another use for is when you use more than one but only one . Set a separate for each , otherwise templates of the same name will overwrite each other. You can also set the variable once instead of passing this to each call to this function.

Example 13.18. fetch()

 

 

<?php include('Smarty.class.php');

$smarty = new Smarty;

 

$smarty->setCaching(true);

 

// only do db calls if cache doesn't exist if(!$smarty->isCached('index.tpl')) {

 

// dummy up some data

$address = '245 N 50th';

$db_data = array(

'City' => 'Lincoln', 'State' => 'Nebraska', 'Zip' => '68502'

);

 

$smarty->assign('Name','Fred');

$smarty->assign('Address',$address);

$smarty->assign($db_data);

 

}

 

// capture the output

$output = $smarty->fetch('index.tpl');

 

// do something with $output here echo $output;

?>

 

Example 13.19. Using fetch() to send an email

The email_body.tpl template

 

 

Dear {$contact.name},

 

Welcome and thankyou for signing up as a member of our user group,

 

Click on the link below to login with your user name of '{$contact.login_id}' so you can post in our forums.

http://{$smarty.server.SERVER_NAME}/login/ List master

Some user group

 

{include file='email_disclaimer.tpl'}

 

 

 

The email_disclaimer.tpl template which uses the {textformat} modifier.

 

 

 

{textformat wrap=40}

Unless you are named "{$contact.name}", you may read only the "odd numbered

words" (every other word beginning with the first) of the message above. If you ha violated that, then you hereby owe the sender 10 GBP for each even

numbered word you have read

{/textformat}

 

 

 

The php script using the PHP mail() [http://php.net/function.mail] function

 

 

<?php

 

// get contact from database eg using pear or adodb

$query = 'select name, email, login_id from contacts where contact_id='.$contact_

$contact = $db->getRow($sql);

$smarty->assign('contact', $contact);

 

mail($contact['email'], 'Subject', $smarty->fetch('email_body.tpl'));

 

?>

 

 

 

See also {fetch} display(), {eval}, and templateExists().

 

Name

 

 

getConfigVars() — returns the given loaded config variable value

 

Description

array getConfigVars(string varname);

 

If no parameter is given, an array of all loaded config variables is returned.

 

Example 13.20. getConfigVars()

 

 

<?php

 

// get loaded config template var #foo#

$myVar = $smarty->getConfigVars('foo');

 

// get all loaded config template vars

$all_config_vars = $smarty->getConfigVars();

 

// take a look at them print_r($all_config_vars);

?>

 

 

 

See also clearConfig(), {config_load}, configLoad() and getTemplateVars().

 

Name

 

 

getRegisteredObject() — returns a reference to a registered object

 

Description

array getRegisteredObject(string object_name);

 

This is useful from within a custom function when you need direct access to a registered object. See the objects page for more info.

 

Example 13.21. getRegisteredObject()

 

 

<?php

function smarty_block_foo($params, $smarty)

{

if (isset($params['object'])) {

// get reference to registered object

$obj_ref = $smarty->getRegisteredObject($params['object']);

// use $obj_ref is now a reference to the object

}

}

?>

 

 

 

See also registerObject(), unregisterObject() and objects page

 

Name

 

 

getTags() — return tags used by template

 

Description

string getTags(object template);

 

This function returns an array of tagname/attribute pairs for all tags used by the template. It uses the following parameters:

 

is the template object.
 

Note

This function is experimental.

 

Example 13.22. getTags()

 

 

<?php include('Smarty.class.php');

$smarty = new Smarty;

 

// create template object

$tpl = $smarty->createTemplate('index.tpl');

 

// get tags

$tags = $smarty->getTags($tpl); print_r($tags);

?>

 

Name

 

 

getTemplateVars() — returns assigned variable value(s)

 

Description

array getTemplateVars(string varname);

 

If no parameter is given, an array of all assigned variables are returned.

 

Example 13.23. getTemplateVars

 

 

<?php

// get assigned template var 'foo'

$myVar = $smarty->getTemplateVars('foo');

 

// get all assigned template vars

$all_tpl_vars = $smarty->getTemplateVars();

 

// take a look at them print_r($all_tpl_vars);

?>

 

 

 

See also assign(), {assign}, append(), clearAssign(), clearAllAssign() and

getConfigVars()

 

Name

 

 

isCached() — returns true if there is a valid cache for this template

 

Description

bool isCached(string template,

string cache_id, string compile_id);

 

This only works if is set to TRUE, see the caching section for more info.
 

You can also pass a as an optional second parameter in case you want multiple caches for the given template.
 

You  can supply a as an optional third parameter. If you omit that parameter the persistent is used if its set.
 

If you do not want to pass a but want to pass a you have to pass NULL
as a .

 

Technical Note

If isCached() returns TRUE it actually loads the cached output and stores it internally. Any subsequent call to display() or fetch() will return this internally stored output and does not try to reload the cache file. This prevents a race condition that may occur when a second process clears the cache between the calls to isCached() and to display() in the example above. This also means calls to clearCache() and other changes of the cache-settings may have no effect after isCached() returned TRUE.

 

Example 13.24. isCached()

 

 

<?php

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

if(!$smarty->is_cached('index.tpl')) {

// do database calls, assign vars here

}

 

$smarty->display('index.tpl');

?>

 

Example 13.25. isCached() with multiple-cache template

 

 

<?php

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

if(!$smarty->is_cached('index.tpl', 'FrontPage')) {

// do database calls, assign vars here

}

 

$smarty->display('index.tpl', 'FrontPage');

?>

 

 

 

See also clearCache(), clearAllCache(), and caching section.

 

Name

 

 

loadFilter() — load a filter plugin

 

Description

void loadFilter(string type,

string name);

 

The first argument specifies the type of the filter to load and can be one of the following: pre, post or

output. The second argument specifies the of the filter plugin.

 

Example 13.26. Loading filter plugins

 

 

<?php

 

// load prefilter named 'trim'

$smarty->loadFilter('pre', 'trim');

 

// load another prefilter named 'datefooter'

$smarty->loadFilter('pre', 'datefooter');

 

// load output filter named 'compress'

$smarty->loadFilter('output', 'compress');

 

?>

 

 

 

See also registerFilter(), and advanced features.

 

Name

 

 

registerFilter() — dynamically register filters

 

Description

void registerFilter(string type,

mixed callback);

 

Use this to dynamically register filters to operate on a templates. It uses the following parameters:

 

defines the type of the filter. Valid values are "pre", "post", "output" and "variable".
 

defines the PHP callback. it can be either:
 

A string containing the function
 

An array of the form array(&$object, $method) with &$object being a reference to an object and $method being a string containing the method-name
An array of the form array($class, $method) with $class being the class name and
$method being a method of the class.

Technical Note

If the chosen callback is of the form array(&$object, $method), only one instance of the same class and with the same $method can be registered. The latest registered

callback will be used in such a scenario.

 

A prefilter runs through the template source before it gets compiled. See template prefilters for more information on how to setup a prefiltering function.

 

A postfilter runs through the template code after it was compiled to PHP. See template postfilters for more information on how to setup a postfiltering function.

 

A outputfilter operates on a template's output before it is displayed. See template output filters for more information on how to set up an output filter function.

 

See  also unregisterFilter(), loadFilter(), , template pre filters template post filters template output filters section.

 

Name

 

 

registerPlugin() — dynamically register plugins

 

Description

void registerPlugin(string type,

string name, mixed callback, bool cacheable,

mixed cache_attrs);

 

This method registers functions or methods defined in your script as plugin. It uses the following parameters:

 

defines the type of the plugin. Valid values are "function", "block", "compiler" and "modifier".
 

defines the name of the plugin.
 

defines the PHP callback. it can be either:
 

A string containing the function
 

An array of the form array(&$object, $method) with &$object being a reference to an object and $method being a string containing the method-name
 

An array of the form array($class, $method) with $class being the class name and
$method being a method of the class.

 

can be omitted in most cases. See controlling cacheability of plugins output on how to use them properly.
 

Example 13.27. register a function plugin

 

 

<?php

$smarty->registerPlugin("function","date_now", "print_current_date");

 

function print_current_date($params, $smarty)

{

if(empty($params["format"])) {

$format = "%b %e, %Y";

} else {

$format = $params["format"];

}

return strftime($format,time());

}

?>

 

 

 

And in the template

 

 

 

{date_now}

 

{* or to format differently *}

{date_now format="%Y/%m/%d"}

 

Example 13.28. register block function plugin

 

 

<?php

// function declaration

function do_translation ($params, $content, $smarty, &$repeat, $template)

{

if (isset($content)) {

$lang = $params["lang"];

// do some translation with $content return $translation;

}

}

 

// register with smarty

$smarty->registerPlugin("block","translate", "do_translation");

?>

 

 

 

Where the template is:

 

 

 

{translate lang="br"}Hello, world!{/translate}

 

 

 

Example 13.29. register modifier plugin

 

 

<?php

 

// let's map PHP's stripslashes function to a Smarty modifier.

$smarty->registerPlugin("modifier","ss", "stripslashes");

 

?>

 

 

In the template, use ss to strip slashes.

 

 

<?php

{$var|ss}

?>

 

 

See also unregisterPlugin(), plugin functions, plugin block functions, plugin compiler functions, and the creating plugin modifiers section.

 

Name

 

 

registerObject() — register an object for use in the templates

 

Description

void registerObject(string object_name,

object object,

array allowed_methods_properties, boolean format,

array block_methods);

 

Note

When you register/assign objects to templates, be sure that all properties and methods accessed from the template are for presentation purposes only. It is very easy to inject application logic through objects, and this leads to poor designs that are difficult to manage. See the Best Practices section of the Smarty website.

 

See the objects section for more information.

 

See also getRegisteredObject(), and unregisterObject().

 

Name

 

 

registerResource() — dynamically register resources

 

Description

void registerResource(string name,

array resource_funcs);

 

Use this to dynamically register a resource plugin with Smarty. Pass in the of the resource and the array of PHP functions implementing it. See template resources for more information on how to setup a function for fetching templates.

Technical Note

A resource name must be at least two characters in length. One character resource names will be ignored and used as part of the file path, such as $smarty->display('c:/path/to/ index.tpl');

The php-function-array must have 4 or 5 elements.
 

With 4 elements the elements are the functions-callbacks for the respective source, timestamp, secure and trusted functions of the resource.
With 5 elements the first element has to be an object reference or a class name of the object or class implementing the resource and the 4 following elements have to be the method names implementing source, timestamp, secure and trusted.
 

Example 13.30. registerResource()

 

 

<?php

$smarty->register->resource('db', array(

'db_get_template', 'db_get_timestamp', 'db_get_secure', 'db_get_trusted')

);

?>

 

 

 

See also unregisterResource() and the template resources section.

 

Name

 

 

templateExists() — checks whether the specified template exists

 

Description

bool templateExists(string template);

 

It can accept either a path to the template on the filesystem or a resource string specifying the template.

 

Example 13.31. templateExists()

This example uses $_GET['page'] to {include} a content template. If the template does not exist then an error page is displayed instead. First the page_container.tpl

 

 

 

<html>

<head><title>{$title}</title></head>

<body>

{include file='page_top.tpl'}

 

{* include middle content page *}

{include file=$content_template}

 

{include file='page_footer.tpl'}

</body>

 

 

 

And the php script

 

 

 

<?php

 

// set the filename eg index.inc.tpl

$mid_template = $_GET['page'].'.inc.tpl';

 

if( !$smarty->templateExists($mid_template) ){

$mid_template = 'page_not_found.tpl';

}

$smarty->assign('content_template', $mid_template);

 

$smarty->display('page_container.tpl');

 

?>

 

 

 

See also display(), fetch(), {include} and {insert}

 

Name

 

 

unregisterFilter() — dynamically unregister a filter

 

Description

void unregisterFilter(string type,

mixed callback);

 

Use this to dynamically unregister filters. It uses the following parameters:

 

defines the type of the filter. Valid values are "pre", "post", "output" and "variable".
 

defines the PHP callback. it can be either:
 

A string containing the function
 

An array of the form array(&$object, $method) with &$object being a reference to an object and $method being a string containing the method-name
An array of the form array($class, $method) with $class being the class name and
$method being a method of the class.

See also registerFilter().

 

Name

 

 

unregisterPlugin — dynamically unregister plugins

 

Description

void unregisterPlugin(string type,

string name);

 

This method unregisters plugins which previously have been registered by registerPlugin(), It uses the following parameters:

 

defines the type of the plugin. Valid values are "function", "block", "compiler" and "modifier".
 

defines the name of the plugin.
 

Example 13.32. unregister function plugin

 

 

<?php

 

// we don't want template designers to have access to function plugin "date_now"

$smarty->unregisterPlugin("function","date_now");

 

?>

 

 

 

See also registerPlugin().

 

Name

 

 

unregisterObject() — dynamically unregister an object

 

Description

void unregisterObject(string object_name);

 

See also registerObject() and objects section

 

Name

 

 

unregisterResource() — dynamically unregister a resource plugin

 

Description

void unregisterResource(string name);

 

Pass in the of the resource.

 

Example 13.33. unregisterResource()

 

 

<?php

 

$smarty->unregister_resource('db');

 

?>

 

 

 

See also registerResource() and template resources

 

Name

 

 

testInstall() — checks Smarty installation

 

Description

void testInstall();

 

This function verifies that all required working folders of the Smarty installtion can be accessed. It does output a corresponding protocoll.

 

Example 13.34. testInstall()

 

 

<?php require_once('Smarty.class.php');

$smarty->testInstall();

?>

 

 

Chapter 14. Caching

Caching is used to speed up a call to display() or fetch() by saving its output to a file. If a cached version of the call is available, that is displayed instead of regenerating the output. Caching can speed things up tremendously, especially templates with longer computation times. Since the output of display() or fetch() is cached, one cache file could conceivably be made up of several template files, config files, etc.

 

Since templates are dynamic, it is important to be careful what you are caching and for how long. For instance, if you are displaying the front page of your website that does not change its content very often, it might work well to cache this page for an hour or more. On the other hand, if you are displaying a page with a timetable containing new information by the minute, it would not make sense to cache this page.

 

Setting Up Caching

The first thing to do is enable caching by setting = 1 (or 2).

 

Example 14.1. Enabling caching

 

 

<?php require('Smarty.class.php');

$smarty = new Smarty;

 

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

$smarty->display('index.tpl');

?>

 

 

 

With caching enabled, the function call to display('index.tpl') will render the template as usual, but also saves a copy of its output to a file (a cached copy) in the . On the next call to display('index.tpl'), the cached copy will be used instead of rendering the template again.

 

Technical Note

The files in the are named similar to the template name. Although they end in the

.php extention, they are not intended to be directly executable. Do not edit these files!

 

Each cached page has a limited lifetime determined by . The default value is 3600 seconds ie an hour. After that time expires, the cache is regenerated. It is possible to give individual caches their own expiration time by setting =2. See for more details.

 

Example 14.2. Setting $cache_lifetime per cache

 

 

<?php require('Smarty.class.php');

$smarty = new Smarty;

 

$smarty->caching = Smarty::CACHING_LIFETIME_SAVED; // lifetime is per cache

 

// set the cache_lifetime for index.tpl to 5 minutes

$smarty->cache_lifetime = 300;

$smarty->display('index.tpl');

 

// set the cache_lifetime for home.tpl to 1 hour

$smarty->cache_lifetime = 3600;

$smarty->display('home.tpl');

 

// NOTE: the following $cache_lifetime setting will not work when $caching = 2.

// The cache lifetime for home.tpl has already been set

// to 1 hour, and will no longer respect the value of $cache_lifetime.

// The home.tpl cache will still expire after 1 hour.

$smarty->cache_lifetime = 30; // 30 seconds

$smarty->display('home.tpl');

?>

 

 

 

If is enabled, every template file and config file that is involved with the cache file is checked for modification. If any of the files have been modified since the cache was generated, the cache is immediately regenerated. This is a slight overhead so for optimum performance, set

to FALSE.

Example 14.3. Enabling $compile_check

 

 

<?php require('Smarty.class.php');

$smarty = new Smarty;

 

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

$smarty->compile_check = true;

 

$smarty->display('index.tpl');

?>

 

 

 

If is enabled, the cache files will always be regenerated. This effectively turns off caching. is usually for debugging purposes only, a more efficient way of disabling

caching is to set = 0.

The is_cached() function can be used to test if a template has a valid cache or not. If you have a cached template that requires something like a database fetch, you can use this to skip that process.

 

Example 14.4. Using is_cached()

 

 

<?php require('Smarty.class.php');

$smarty = new Smarty;

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT; if(!$smarty->is_cached('index.tpl')) {

// No cache available, do variable assignments here.

$contents = get_database_contents();

$smarty->assign($contents);

}

 

$smarty->display('index.tpl');

?>

 

 

 

You can keep parts of a page dynamic with the {insert} template function. Let's say the whole page can be cached except for a banner that is displayed down the side of the page. By using the {insert} function for the banner, you can keep this element dynamic within the cached content. See the documentation on

{insert} for more details and examples.

You can clear all the cache files with the clear_all_cache() function, or individual cache files and groups with the clear_cache() function.

 

Example 14.5. Clearing the cache

 

 

<?php require('Smarty.class.php');

$smarty = new Smarty;

 

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

// clear only cache for index.tpl

$smarty->clear_cache('index.tpl');

 

// clear out all cache files

$smarty->clear_all_cache();

 

$smarty->display('index.tpl');

?>

 

 

 

Multiple Caches Per Page

You can have multiple cache files for a single call to display() or fetch(). Let's say that a call to

display('index.tpl') may have several different output contents depending on some condition,

 

and you want separate caches for each one. You can do this by passing a as the second parameter to the function call.

 

Example 14.6. Passing a $cache_id to display()

 

 

<?php require('Smarty.class.php');

$smarty = new Smarty;

 

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

$my_cache_id = $_GET['article_id'];

 

$smarty->display('index.tpl', $my_cache_id);

?>

 

 

 

Above, we are passing the variable $my_cache_id to display() as the . For each unique value of $my_cache_id, a separate cache will be generated for index.tpl. In this example, article_id was passed in the URL and is used as the .

 

Technical Note

Be very cautious when passing values from a client (web browser) into Smarty or any PHP application. Although the above example of using the article_id from the URL looks handy, it could have bad consequences. The is used to create a directory on the file system, so if the user decided to pass an extremely large value for article_id, or write a script that sends random article_id's at a rapid pace, this could possibly cause problems at the server level. Be sure to sanitize any data passed in before using it. In this instance, maybe you know the article_id has a length of ten characters and is made up of alpha-numerics only, and must be a valid article_id in the database. Check for this!

 

Be sure to pass the same as the second parameter to is_cached() and clear_cache().

 

Example 14.7. Passing a cache_id to is_cached()

 

 

<?php require('Smarty.class.php');

$smarty = new Smarty;

 

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

$my_cache_id = $_GET['article_id'];

 

if(!$smarty->is_cached('index.tpl',$my_cache_id)) {

// No cache available, do variable assignments here.

$contents = get_database_contents();

$smarty->assign($contents);

}

 

$smarty->display('index.tpl',$my_cache_id);

?>

 

 

 

You  can  clear  all  caches  for a particular by passing NULL as the first parameter to

clear_cache().

 

Example 14.8. Clearing all caches for a particular $cache_id

 

 

<?php require('Smarty.class.php');

$smarty = new Smarty;

 

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

// clear all caches with "sports" as the $cache_id

$smarty->clear_cache(null,'sports');

 

$smarty->display('index.tpl','sports');

?>

 

 

 

In this manner, you can “group” your caches together by giving them the same .

Cache Groups

You  can  do  more  elaborate  grouping  by setting up groups. This is accomplished by separating each sub-group with a vertical bar | in the value. You can have as many sub- groups as you like.

You can think of cache groups like a directory hierarchy. For instance, a cache group of 'a|b|c'
could be thought of as the directory structure '/a/b/c/'.

 

clear_cache(null,'a|b|c') would be like removing the files '/a/b/c/*'. clear_cache(null,'a|b') would be like removing the files '/a/b/*'.
If you specify a such as clear_cache(null,'a|b','foo') it is treated as an appended cache group '/a/b/c/foo/'.
If you specify a template name such as clear_cache('foo.tpl','a|b|c') then Smarty will attempt to remove '/a/b/c/foo.tpl'.
You CANNOT remove a specified template name under multiple cache groups such as '/a/b/*/ foo.tpl', the cache grouping works left-to-right ONLY. You will need to group your templates under a single cache group heirarchy to be able to clear them as a group.
 

Cache grouping should not be confused with your template directory heirarchy, the cache grouping    has no knowledge of how your templates are structured. So for example, if you have  a template structure like themes/blue/index.tpl and you want to be able to clear all the cache files for    the “blue” theme, you will need to create a cache group structure that mimics your template file structure, such as display('themes/blue/index.tpl','themes|blue'), then clear them with clear_cache(null,'themes|blue').

 

Example 14.9. $cache_id groups

 

 

<?php require('Smarty.class.php');

$smarty = new Smarty;

 

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

// clear all caches with 'sports|basketball' as the first two cache_id groups

$smarty->clear_cache(null,'sports|basketball');

 

// clear all caches with "sports" as the first cache_id group. This would

// include "sports|basketball", or "sports|(anything)|(anything)|(anything)|..."

$smarty->clear_cache(null,'sports');

 

// clear the foo.tpl cache file with "sports|basketball" as the cache_id

$smarty->clear_cache('foo.tpl','sports|basketball');

 

 

$smarty->display('index.tpl','sports|basketball');

?>

 

 

 

Controlling Cacheability of Plugins' Output

The cacheability of plugins can be declared when registering them. The third parameter to

registerPlugin() is called and defaults to TRUE.

When registering a plugin with $cacheable=false the plugin is called everytime the page is displayed, even if the page comes from the cache. The plugin function behaves a little like an {insert} function.

 

In contrast to {insert} the attributes to the plugins are not cached by default. They can be declared to be cached with the fourth parameter . is an array of attribute-names that should be cached, so the plugin-function get value as it was the time the page was written to cache everytime it is fetched from the cache.

 

Example 14.10. Preventing a plugin's output from being cached

 

 

<?php

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

function remaining_seconds($params, $smarty) {

$remain = $params['endtime'] - time(); if($remain >= 0){

return $remain . ' second(s)';

}else{

return 'done';

}

}

 

$smarty->registerPlugin('function','remaining', 'remaining_seconds', false, array(

 

if (!$smarty->isCached('index.tpl')) {

// fetch $obj from db and assign...

$smarty->assignByRef('obj', $obj);

}

 

$smarty->display('index.tpl');

?>

 

 

 

where index.tpl is:

 

 

Time Remaining: {remaining endtime=$obj->endtime}

 

 

 

The number of seconds till the endtime of $obj is reached changes on each display of the page, even if the page is cached. Since the endtime attribute is cached the object only has to be pulled from the database when page is written to the cache but not on subsequent requests of the page.

 

Example 14.11. Preventing a whole passage of a template from being cached

 

 

index.php:

 

<?php

$smarty->caching = Smarty::CACHING_LIFETIME_CURRENT;

 

function smarty_block_dynamic($param, $content, $smarty) { return $content;

}

$smarty->registerPlugin('block','dynamic', 'smarty_block_dynamic', false);

 

$smarty->display('index.tpl');

?>

 

 

 

where index.tpl is:

 

 

Page created: {'0'|date_format:'%D %H:%M:%S'}

 

{dynamic}

 

Now is: {'0'|date_format:'%D %H:%M:%S'}

 

... do other stuff ...

 

{/dynamic}

 

 

 

When reloading the page you will notice that both dates differ. One is “dynamic” one is “static”. You can do everything between {dynamic}...{/dynamic} and be sure it will not be cached like the rest of the page.

 

 

Chapter 15. Advanced Features

Security

Security is good for situations when you have untrusted parties editing the templates eg via ftp, and you want to reduce the risk of system security compromises through the template language.

The settings of the security policy are defined by properties of an instance of the Smarty_Security class. These are the possible settings:

determineshowSmartytohandlePHPcodeembeddedintemplates.Possiblevalues are:
Smarty::PHP_PASSTHRU -> echo PHP tags as they are
 

Smarty::PHP_QUOTE -> escape tags as entities
 

Smarty::PHP_REMOVE -> remove php tags
 

Smarty::PHP_ALLOW -> execute php tags The default value is Smarty::PHP_PASSTHRU.
If security is enabled the setting of the Smarty object is not checked for security.

 

is an array of template directories that are considered secure.  concidered secure implicitly. The default is an empty array.
isanarrayofalldirectoriesthatareconsideredtrusted.Trusteddirectoriesarewhere youkeepphpscriptsthatareexecuteddirectlyfromthetemplateswith {include_php}. The default is an empty array.
is an array of classes that are considered trusted. The default is an empty array which allows access to all static classes. To disable access to all static classes set $static_classes = null.
is an array of PHP functions that are considered trusted and can be used from within template. To disable access to all PHP functions set $php_functions  =  null.  An  empty  array ( $php_functions = array() ) will allow all PHP functions. The default is array('isset', 'empty', 'count', 'sizeof', 'in_array', 'is_array','time','nl2br').
is an array of PHP functions that are considered trusted and can be used from withintemplateasmodifier.TodisableaccesstoallPHPmodifierset$php_modifier=null.An empty array ( $php_modifier = array() ) will allow all PHP functions. The default is array('escape','count').
isanarrayofstreamsthatareconsideredtrustedandcanbeusedfromwithintemplate.To disable access to all streams set $streams = null. An empty array ( $streams = array() ) will allow all streams. The default is array('file').
is a boolean flag which controls if constants can be accessed by the template. The default is "true".
isabooleanflagwhichcontrolsifthePHPsuperglobalscanbeaccessed by the template. The default is "true".
is a boolean flag which controls if {php} and {include_php} tags can be used by the template. The default is "false".
 

If security is enabled, no private methods, functions or properties of static classes or assigned objects can be accessed (beginningwith '_') by the template.

 

To customize the security policy settings you can extend the Smarty_Security class or create an instance of it.

 

Example 15.1. Setting security policy by extending the Smarty_Security class

 

 

<?php

require 'Smarty.class.php';

 

class My_Security_Policy extends Smarty_Security {

// disable all PHP functions public $php_functions = null;

// remove PHP tags

public $php_handling = Smarty::PHP_REMOVE;

// allow everthing as modifier public $modifiers = array();

}

$smarty = new Smarty;

// enable security

$smarty->enableSecurity('My_Security_Policy');

?>

 

 

Example 15.2. Setting security policy by instance of the Smarty_Security class

 

 

<?php

require 'Smarty.class.php';

$smarty = new Smarty;

$my_security_policy = new Smarty_Security;

// disable all PHP functions

$my_security_policy->php_functions = null;

// remove PHP tags

$my_security_policy->php_handling = Smarty::PHP_REMOVE;

// allow everthing as modifier

$my_security_policy->$modifiers = array();

// enable security

$smarty->enableSecurity($my_security_policy);

?>

 

Example 15.3. Enable security with the default settings

 

 

<?php

require 'Smarty.class.php';

$smarty = new Smarty;

// enable default security

$smarty->enableSecurity();

?>

 

 

Note

Must security policy settings are only checked when the template gets compiled. For that reasion you should delete all cached and compiled template files when you change your security settings.

 

Changing settings by template

Normally you configure the Smarty settings by modifying the Smarty class variables. Furthermore you can register plugins, filters etc. with Smarty functions. Modifications done to the Smarty object will be global for all templates.

 

However the Smarty class variables and functions can be accessed or called by induvidual template objects. Modification done to a template object will apply only for that template and its included subtemplates.

 

Example 15.4. changing Smarty settings by template

 

 

<?php

$tpl = $smarty->createTemplate('index.tpl);

$tpl->cache_lifetime = 600;

//or

$tpl->setCacheLifetime(600);

$smarty->display($tpl);

?>

 

 

 

Example 15.5. register plugins by template

 

 

<?php

$tpl = $smarty->createTemplate('index.tpl);

$tpl->registerPlugin('modifier','mymodifier');

$smarty->display($tpl);

?>

 

Template Inheritance

Inheritance brings the concept of Object Oriented Programming to templates, allowing you to define one (or more) base templates that can be extended by child templates. Extending means that the child template can override all or some of the parent named block areas.

 

The inheritance tree can be as big as you want (meaning you can extend a file that extends another one that extends another one and so on..), but be aware that all files have to be checked for modifications at runtime so the more inheritance the more overhead you add.
 

The child templates can not define any content besides what's inside {block} tags they override, anything outside of {block} tags will be removed.
 

The content of {block} tags from child and parent templates can be merged by the
append or prepend {block} tag option flags and {$smarty.block.parent} or

{$smarty.block.child} placeholders.

 

Template inheritance is a compile time process which does create a single compiled template file. Compared to corresponding solutions based on subtemplates included with the {include} tag it does have much better performance when redering.
 

The child template does extend its parent defined with the {extends} tag, which must be the first line in the child template. Instead of using the {extends} tags in the template files you can define the whole template inheritance tree in the PHP script when you are calling fetch() or display() with the extends: template resource type. The later provides even more flexibillity.
 

Note

If you have a subtemplate which is included with {include} and it does contain {block} areas it does work only if the {include} itself is called from within a surrounding {block}. In the final parent template you may need a dummy {block} for it.

 

Example 15.6. Template inheritance example

layout.tpl (parent)

 

 

<html>

<head>

<title>{block name=title}Default Page Title{/block}</title>

<span style="color: blue">{block name=head}{/block}</span>

</head>

<body>

{block name=body}{/block}

</body>

</html>

 

 

myproject.tpl (child)

 

 

{extends file=layout.tpl}

{block name=head}

<link href="/css/mypage.css" rel="stylesheet" type="text/css"/>

<script src="/js/mypage.js"></script>

{/block}

 

 

 

myproject.tpl (grandchild)

 

 

{extends file=project.tpl}

{block name=title}My Page Title{/block}

{block name=head}

<link href="/css/mypage.css" rel="stylesheet" type="text/css"/>

<script src="/js/mypage.js"></script>

{/block}

{block name=body}My HTML Page Body goes here{/block}

 

 

To render the above use

 

 

$smarty->display('mypage.tpl');

The resulting output is

 

 

<html>

<head>

<title>My Page Title</title>

<link href="/css/mypage.css" rel="stylesheet" type="text/css"/>

<script src="/js/mypage.js"></script>

</head>

<body>

My HTML Page Body goes here

</body>

</html>

 

Example 15.7. Template inheritance by template resource extends:

Instead of using {extends} tags in the template files you can define the inheritance tree in your PHP script by using the extends: resource type.

 

The code below will return same result as the example above.

 

 

 

<?php

$smarty->display('extends:layout.tpl|myproject.tpl|mypage.tpl');

?>

 

 

 

See also {block}, {extends} and extends: resource

 

Streams

Streams allow you to use PHP streams as a template resource or a variable resource. The syntax is much the same a traditional template resource names.

 

Smarty will first look for a registered template resource. If nothing is found, it will check if a PHP stream is available. If a stream is available, Smarty will use it to fetch the template.

 

Note

You can further define allowed streams with security enabled.

 

Example 15.8. Stream from PHP

 

Using a PHP stream for a template resource from the display() function.

 

 

 

$smarty->display('foo:bar.tpl');

 

 

 

Example 15.9. Stream from Template

 

Using a PHP stream for a template resource from within a template.

 

 

 

{include file="foo:bar.tpl"}

 

 

 

You can also use streams to call variables. {$foo:bar} will use the foo://bar stream to get the template variable.

 

Example 15.10. Stream Variable

 

Using a PHP stream for a template variable resource from within a template.

 

 

 

{$foo:bar}

 

 

 

See also Template Resources

 

Objects

Smarty allows access to PHP objects [http://php.net/object] through the templates.

 

Note

When you assign/register objects to templates, be sure that all properties and methods accessed from the template are for presentation purposes only. It is very easy to inject application logic through objects, and this leads to poor designs that are difficult to manage. See the Best Practices section of the Smarty website.

 

There are two ways to access them.

 

One way is to register objects to the template, then use access them via syntax similar to custom functions.
The other way is to assign() objects to the templates and access them much like any other assigned variable.
 

The first method has a much nicer template syntax. It is also more secure, as a registered object can      be restricted to certain methods or properties. However, a registered object cannot be looped over or assigned in arrays of objects, etc. The method you choose will be determined by your needs, but use the first method whenever possible to keep template syntax to a minimum.

 

If security is enabled, no private methods or functions can be accessed (beginningwith '_'). If a method and property of the same name exist, the method will be used.

 

You can restrict the methods and properties that can be accessed by listing them in an array as the third registration parameter.

 

By default, parameters passed to objects through the templates are passed the same way custom functions get them. An associative array is passed as the first parameter, and the smarty object as the second. If you want the parameters passed one at a time for each argument like traditional object parameter passing, set the fourth registration parameter to FALSE.

 

The optional fifth parameter has only effect with being TRUE and contains a list of methods that should be treated as blocks. That means these methods have a closing tag in the template ({foobar-

>meth2}...{/foobar->meth2}) and the parameters to the methods have the same synopsis as the parameters for   block-function-plugins: They get the four parameters , ,

and and they also behave like block-function-plugins.

 

Example 15.11. Using a registered or assigned object

 

 

<?php

// the object

 

class My_Object {

function meth1($params, $smarty_obj) { return 'this is my meth1';

}

}

 

$myobj = new My_Object;

 

// registering the object (will be by reference)

$smarty->register_object('foobar',$myobj);

 

// if we want to restrict access to certain methods or properties, list them

$smarty->register_object('foobar',$myobj,array('meth1','meth2','prop1'));

 

// if you want to use the traditional object parameter format, pass a boolean of

$smarty->register_object('foobar',$myobj,null,false);

 

// We can also assign objects. assign_by_ref when possible.

$smarty->assign_by_ref('myobj', $myobj);

 

$smarty->display('index.tpl');

?>

 

 

 

And here's how to access your objects in index.tpl:

 

 

{* access our registered object *}

{foobar->meth1 p1='foo' p2=$bar}

 

{* you can also assign the output *}

{foobar->meth1 p1='foo' p2=$bar assign='output'} the output was {$output}

 

{* access our assigned object *}

{$myobj->meth1('foo',$bar)}

 

 

 

See also register_object() and assign().

Static Classes

You can directly access static classes. The syntax is the same as in PHP.

 

Note

Direct access to PHP classes is not recommended. This ties the underlying application code structure directly to the presentation, and also complicates template syntax. It is recommended to register plugins which insulate templates from PHP classes/objects. Use at your own discretion. See the Best Practices section of the Smarty website.

Example 15.12. static class access syntax

 

 

{assign var=foo value=myclass::BAR}  <--- class constant BAR

 

{assign var=foo value=myclass::method()}  <--- method result

 

{assign var=foo value=myclass::method1()->method2}  <--- method chaining

 

{assign var=foo value=myclass::$bar}  <--- property bar of class myclass

 

{assign var=foo value=$bar::method} <--- using Smarty variable bar as class name

 

 

 

 

Prefilters

Template prefilters are PHP functions that your templates are ran through before they are compiled. This is good for preprocessing your templates to remove unwanted comments, keeping an eye on what people are putting in their templates, etc.

Prefilters can be either registered or loaded from the plugins directory by using loadFilter() function or by setting the variable.

Smarty will pass the template source code as the first argument, and expect the function to return the resulting template source code.

Example 15.13. Using a template prefilter

This will remove all the html comments in the template source.

 

 

<?php

// put this in your application

function remove_dw_comments($tpl_source, $smarty)

{

return preg_replace("/<!--#.*-->/U",'',$tpl_source);

}

 

// register the prefilter

$smarty->registerFilter('pre','remove_dw_comments');

$smarty->display('index.tpl');

?>

 

See also registerFilter(), postfilters and loadFilter().

 

Postfilters

Template postfilters are PHP functions that your templates are ran through after they are compiled. Postfilters can be either registered or loaded from the plugins directory by using the loadFilter() function or by setting the variable. Smarty will pass the compiled template code as the first argument, and expect the function to return the result of the processing.

 

Example 15.14. Using a template postfilter

 

 

<?php

// put this in your application

function add_header_comment($tpl_source, $smarty)

{

return "<?php echo \"<!-- Created by Smarty! -->\n\"; ?>\n".$tpl_source;

}

 

// register the postfilter

$smarty->registerFilter('post','add_header_comment');

$smarty->display('index.tpl');

?>

 

 

 

The postfilter above will make the compiled Smarty template index.tpl look like:

 

 

<!-- Created by Smarty! -->

{* rest of template content... *}

 

 

 

See also registerFilter(), prefilters, outputfilters, and loadFilter().

 

Output Filters

When the template is invoked via display() or fetch(), its output can be sent through one or more output filters. This differs from postfilters because postfilters operate on compiled templates before they are saved to the disk, whereas output filters operate on the template output when it is executed.

 

Output filters can be either registered or loaded from the plugins directory by using the loadFilter() method or by setting the variable. Smarty will pass the template output as the first argument, and expect the function to return the result of the processing.

 

Example 15.15. Using a template outputfilter

 

 

<?php

// put this in your application

function protect_email($tpl_output, $smarty)

{

$tpl_output =

preg_replace('!(\S+)@([a-zA-Z0-9\.\-]+\.([a-zA-Z]{2,3}|[0-9]{1,3}))!', '$1%40$2', $tpl_output);

return $tpl_output;

}

 

// register the outputfilter

$smarty->registerFilter("output","protect_email");

$smarty->display("index.tpl');

 

// now any occurrence of an email address in the template output will have

// a simple protection against spambots

?>

 

 

 

See    also  registerFilter(),  loadFilter(), , postfilters and

.

 

Cache Handler Function

As an alternative to using the default file-based caching mechanism, you can specify a custom cache handling function that will be used to read, write and clear cached files.

 

Create a function in your application that Smarty will use as a cache handler. Set the name of it in the class variable. Smarty will now use this to handle cached data.

 

The first argument is the action, which will be one of read, write and clear.
 

The second parameter is the Smarty object.
 

The third parameter is the cached content. Upon a write, Smarty passes the cached content in these parameters. Upon a read, Smarty expects your function to accept this parameter by reference and populate it with the cached data. Upon a clear, pass a dummy variable here since it is not used.
 

The fourth parameter is the of the template file, needed for read/write.
 

The fifth parameter is the optional .
 

The sixth is the optional .
 

The seventh and last parameter was added in Smarty-2.6.0.
switch ($action) { case 'read':

// read cache from database

$results = mysql_queryA(d"vsaenlceedcFteaCtuarcesheContents from CACHE_PAGES where CacheID='$C if(!$results) {

$smarty_obj->_triggerError_msg('cache_handler: query failed.');

Exa}mple 15.16. Example using MySQL as a cache source

$row = mysql_fetch_array($results,MYSQL_ASSOC);

 

if($use_gzip && function_exists('gzuncompress')) {

$cache_content = gzuncompress($row['CacheContents']);

} else {

$cache_content = $row['CacheContents'];

}

$return = $results; break;

case 'write':

// save cache to database

 

if($use_gzip && function_exists("gzcompress")) {

// compress the contents for storage efficiency

$contents = gzcompress($cache_content);

} else {

$contents = $cache_content;

}

$results = mysql_query("replace into CACHE_PAGES values( '$CacheID',

'".addslashes($contents)."') ");

if(!$results) {

$smarty_obj->_triggerError_msg('cache_handler: query failed.');

}

$return = $results; break;

case 'clear':

// clear cache info

if(empty($cache_id) && empty($compile_id) && empty($tpl_file)) {

// clear them all

$results = mysql_query('delete from CACHE_PAGES');

} else {

$results = mysql_query("delete from CACHE_PAGES where CacheID='$CacheID'");

}

if(!$results) {

$smarty_obj->_triggerError_msg('cache_handler: query failed.');

}

$return = $results; break;

default:

// error, unknown action

$smarty_obj->_triggerError_msg("cache_handler: unknown action \"$action\"");

$return = false; break;

}

mysql_close($link); return $return;

 

}

 

?>

 

Resources

The templates may come from a variety of sources. When you display() or fetch() a template, or when you include a template from within another template, you supply a resource type, followed     by the appropriate path and template name. If a resource is not explicitly given, the value of

is assumed.

 

Templates from $template_dir

Templates from the do not require a template resource, although you can use the

file: resource for consistancy. Just supply the path to the template you want to use relative to the root directory (no leading slash.)

 

Example 15.17. Using templates from the $template_dir

 

 

<?php

$smarty->display('index.tpl');

$smarty->display('file:index.tpl'); // same as above

?>

 

 

From within a Smarty template

 

 

 

{include file='index.tpl'}

{include file='file:index.tpl'} {* same as above *}

 

 

Templates from any directory

Templates outside of the require the file: template resource type, followed by the absolute path to the template (with leading slash.)

 

Note

With security enabled, access to templates outside of the template_dir is not allowed.

 

Example 15.18. Using templates from any directory

 

 

<?php

$smarty->display('file:/export/templates/index.tpl');

$smarty->display('file:/path/to/my/templates/menu.tpl');

?>

 

 

 

And from within a Smarty template:

 

 

 

{include file='file:/usr/local/share/templates/navigation.tpl'}

 

 

 

Windows Filepaths

If you are using a Windows machine, filepaths usually include a drive letter (C:) at the beginning of the pathname. Be sure to use file: in the path to avoid namespace conflicts and get the desired results.

 

Example 15.19. Using templates from windows file paths

 

 

<?php

$smarty->display('file:C:/export/templates/index.tpl');

$smarty->display('file:F:/path/to/my/templates/menu.tpl');

?>

 

 

 

And from within Smarty template:

 

 

 

{include file='file:D:/usr/local/share/templates/navigation.tpl'}

 

 

Templates from strings

Smarty can render templates from a string by using the string: or eval: resource.

The string: resource behaves much the same as a template file. The template source is compiled from a string and stores the compiled template code for later reuse. Each unique template string will create a new compiled template file. If your template strings are accessed frequently, this is a good choice. If you have frequently changing template strings (or strings with low reuse value), the eval: resource may be a better choice.
The eval: resource evaluates the template source every time a page is rendered. This is a good choice for strings with low reuse value. If the same string is accessed frequently, the string: resource may be a better choice.
 

Note

With a string: resource type, each unique string generates a compiled file. Smarty cannot detect a string that has changed, and therefore will generate a new compiled file for each unique string. It is important to choose the correct resource so that you do not fill your disk space with wasted compiled strings.

 

Example 15.20. Using templates from strings

 

 

<?php

$smarty->assign('foo','value');

$template_string = 'display {$foo} here';

$smarty->display('string:'.$template_string); // compiles for later reuse

$smarty->display('eval:'.$template_string); // compiles every time

?>

 

 

From within a Smarty template

 

 

 

{include file="string:$template_string"} {* compiles for later reuse *}

{include file="eval:$template_string"} {* compiles every time *}

 

 

 

Template inheritance defined by PHP script

The extends: resource is used to define child/parent relationships for template inheritance from the PHP script. For details see section of Template Interitance.

 

Example 15.21. Using template inheritance from the PHP script

 

 

<?php

$smarty->display('extends:parent.tpl|child.tpl|grandchild.tpl');

?>

 

 

 

Note

Use this when inheritance is required programatically. When inheriting within PHP, it is not obvious from the child template what inheritance took place. If you have a choice, it is normally more flexible and intuitive to handle inheritance chains from within the templates.

Templates from other sources

You can retrieve templates using whatever possible source you can access with PHP: databases, sockets, files, etc. You do this by writing resource plugin functions and registering them with Smarty.

 

See resource plugins section for more information on the functions you are supposed to provide.

 

Note

Note that you cannot override the built-in file: resource, but you can provide a resource that fetches templates from the file system in some other way by registering under another resource name.

 

Example 15.22. Using custom resources

 

 

<?php

// put these function somewhere in your application

function db_get_template ($tpl_name, &$tpl_source, $smarty_obj)

{

// do database call here to fetch your template,

// populating $tpl_source with actual template contents

$tpl_source = "This is the template text";

// return true on success, false to generate failure notification return true;

}

 

function db_get_timestamp($tpl_name, &$tpl_timestamp, $smarty_obj)

{

// do database call here to populate $tpl_timestamp

// with unix epoch time value of last template modification.

// This is used to determine if recompile is necessary.

$tpl_timestamp = time(); // this example will always recompile!

// return true on success, false to generate failure notification return true;

}

 

function db_get_secure($tpl_name, $smarty_obj)

{

// assume all templates are secure return true;

}

 

function db_get_trusted($tpl_name, $smarty_obj)

{

// not used for templates

}

 

// register the resource name "db"

$smarty->register_resource("db", array("db_get_template",

"db_get_timestamp", "db_get_secure", "db_get_trusted"));

 

// using resource from php script

$smarty->display("db:index.tpl");

?>

 

 

And from within Smarty template:

 

 

{include file='db:/extras/navigation.tpl'}

 

Default template handler function

You can specify a function that is used to retrieve template contents in the event the template cannot be retrieved from its resource. One use of this is to create templates that do not exist on-the-fly.

 

Example 15.23. Using the default template handler function

 

 

<?php

// put this function somewhere in your application

 

function make_template ($resource_type, $resource_name, &$template_source, &$templ

$smarty_obj)

{

if( $resource_type == 'file' ) {

if ( ! is_readable ( $resource_name )) {

// create the template file, return contents.

$template_source = "This is a new template.";

require_once SMARTY_CORE_DIR . 'core.write_file.php'; smarty_core_write_file( array( 'filename'=>$smarty_obj->template_dir .

return true;

}

} else {

// not a file return false;

}

}

 

// set the default handler

$smarty->default_template_handler_func = 'make_template';

?>

 

 

 

See also Streams

 

 

Chapter 16. Extending Smarty With Plugins

Version 2.0 introduced the plugin architecture that is used for almost all the customizable functionality of Smarty. This includes:

 

functions
modifiers
block functions
compiler functions
prefilters
postfilters
outputfilters
resources
inserts
 

With the exception of resources, backwards compatibility with the old way of registering handler functions via register_* API is preserved. If you did not use the API but instead modified the class variables

$custom_funcs, $custom_mods, and other ones directly, then you will need to adjust your scripts to either use the API or convert your custom functionality into plugins.

 

How Plugins Work

Plugins are always loaded on demand. Only the specific modifiers, functions, resources, etc invoked in the templates scripts will be loaded. Moreover, each plugin is loaded only once, even if you have several different instances of Smarty running within the same request.

 

Pre/postfilters and output filters are a bit of a special case. Since they are not mentioned in the templates, they must be registered or loaded explicitly via API functions before the template is processed. The order in which multiple filters of the same type are executed depends on the order in which they are registered or loaded.

 

The plugins directory can be a string containing a path or an array containing multiple paths. To install a plugin, simply place it in one of the directories and Smarty will use it automatically.

 

Naming Conventions

Plugin files and functions must follow a very specific naming convention in order to be located by Smarty.

 

plugin files must be named as follows:

 

. .php

 

Where type is one of these plugin types:
function
modifier
block
compiler
 

prefilter
postfilter
outputfilter
resource
insert
 

And name should be a valid identifier; letters, numbers, and underscores only, see php variables [http:// php.net/language.variables].
 

Some examples: function.html_select_date.php, resource.db.php, modifier.spacify.php.
 

plugin functions inside the PHP files must be named as follows:

 

smarty_ , _

 

The meanings of type and name are the same as above.
 

An example modifier name foo would be function smarty_modifier_foo().
 

Smarty will output appropriate error messages if the plugin file it needs is not found, or if the file or the plugin function are named improperly.

 

Writing Plugins

Plugins can be either loaded by Smarty automatically from the filesystem or they can be registered at runtime via one of the register_* API functions. They can also be unregistered by using unregister_* API functions.

 

For the plugins that are registered at runtime, the name of the plugin function(s) does not have to follow the naming convention.

 

If a plugin depends on some functionality provided by another plugin (as is the case with some plugins bundled with Smarty), then the proper way to load the needed plugin is this:

 

 

 

<?php

require_once $smarty->_get_plugin_filepath('function', 'html_options');

?>

 

 

 

As a general rule, Smarty object is always passed to the plugins as the last parameter with two exceptions:

 

modifiers do not get passed the Smarty object at all
 

blocks get passed after the Smarty object to keep backwards compatibility to older versions of Smarty.
 

Template Functions

void smarty_function_name( , );

 

 

array ;

object ;

 

All attributes passed to template functions from the template are contained in the as an associative array.

 

The output (return value) of the function will be substituted in place of the function tag in the template, eg the {fetch} function. Alternatively, the function can simply perform some other task without any output, eg the {assign} function.

 

If the function needs to assign some variables to the template or use some other Smarty-provided functionality, it can use the supplied object to do so eg $smarty->foo().

 

Example 16.1. function plugin with output

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: function.eightball.php
Type: function
Name: eightball
Purpose: outputs a random magic answer
* -------------------------------------------------------------

*/

function smarty_function_eightball($params, $smarty)

{

$answers = array('Yes',

'No',

'No way',

'Outlook not so good', 'Ask again soon',

'Maybe in your reality');

 

$result = array_rand($answers); return $answers[$result];

}

?>

 

 

which can be used in the template as:

 

 

Question: Will we ever have time travel? Answer: {eightball}.

 

Example 16.2. function plugin without output

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: function.assign.php
Type: function
Name: assign
Purpose: assign a value to a template variable
* -------------------------------------------------------------

*/

function smarty_function_assign($params, $smarty)

{

if (empty($params['var'])) {

$smarty->triggerError("assign: missing 'var' parameter"); return;

}

 

if (!in_array('value', array_keys($params))) {

$smarty->triggerError("assign: missing 'value' parameter"); return;

}

 

$smarty->assign($params['var'], $params['value']);

}

?>

 

 

 

See also: registerPlugin(), unregisterPlugin().

 

Modifiers

Modifiers are little functions that are applied to a variable in the template before it is displayed or used in some other context. Modifiers can be chained together.

mixed smarty_modifier_name( , ); mixed ;

[mixed , ...];

 

The first parameter to the modifier plugin is the value on which the modifier is to operate. The rest of the parameters are optional, depending on what kind of operation is to be performed.

 

The modifier has to return [http://php.net/return] the result of its processing.

 

Example 16.3. A simple modifier plugin

 

This plugin basically aliases one of the built-in PHP functions. It does not have any additional parameters.

 

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: modifier.capitalize.php
Type: modifier
Name: capitalize
Purpose: capitalize words in the string
* -------------------------------------------------------------

*/

function smarty_modifier_capitalize($string)

{

return ucwords($string);

}

?>

 

Example 16.4. More complex modifier plugin

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: modifier.truncate.php
Type: modifier
Name: truncate
Purpose: Truncate a string to a certain length if necessary,
optionally splitting in the middle of a word, and
appending the $etc string.
* -------------------------------------------------------------

*/

function smarty_modifier_truncate($string, $length = 80, $etc = '...',

$break_words = false)

{

if ($length == 0) return '';

 

if (strlen($string) > $length) {

$length -= strlen($etc);

$fragment = substr($string, 0, $length+1); if ($break_words)

$fragment = substr($fragment, 0, -1);

else

$fragment = preg_replace('/\s+(\S+)?$/', '', $fragment); return $fragment.$etc;

} else

return $string;

}

?>

 

 

 

See also registerPlugin(), unregisterPlugin().

Block Functions

void smarty_block_name( , , , ); array ;

mixed ;

object ;

boolean ;

Block functions are functions of the form: {func} .. {/func}. In other words, they enclose a template block and operate on the contents of this block. Block functions take precedence over custom functions of the same name, that is, you cannot have both custom function {func} and block function {func}..

{/func}.

By default your function implementation is called twice by Smarty: once for the opening tag, and once for the closing tag. (See $repeat below on how to change this.)
 

Only the opening tag of the block function may have attributes. All attributes passed to template functions from the template are contained in the variable as an associative array. The opening tag attributes are also accessible to your function when processing the closing tag.
 

The value of the variable depends on whether your function is called for the opening or closing tag. In case of the opening tag, it will be NULL, and in case of the closing tag it will be the contents of the template block. Note that the template block will have already been processed by Smarty, so all you will receive is the template output, not the template source.
 

The parameter is passed by reference to the function implementation and provides a possibility for it to control how many times the block is displayed. By default is TRUE at the first call of the block-function (the opening tag) and FALSE on all subsequent calls to the block function (the block's closing tag). Each time the function implementation returns with being TRUE, the contents between {func}...{/func} are evaluated and the function implementation is called again with the new block contents in the parameter .
 

If you have nested block functions, it's possible to find out what the parent block function is by accessing

$smarty->_tag_stack variable. Just do a var_dump() [http://php.net/var_dump] on it and the structure should be apparent.

 

Example 16.5. block function

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: block.translate.php
Type: block
Name: translate
Purpose: translate a block of text
* -------------------------------------------------------------

*/

function smarty_block_translate($params, $content, $smarty, &$repeat)

{

// only output on the closing tag if(!$repeat){

if (isset($content)) {

$lang = $params['lang'];

// do some intelligent translation thing here with $content return $translation;

}

}

}

?>

 

 

 

See also: registerPlugin(), unregisterPlugin().

 

Compiler Functions

Compiler functions are called only during compilation of the template. They are useful for injecting PHP code or time-sensitive static content into the template. If there is both a compiler function and a custom function registered under the same name, the compiler function has precedence.

mixed smarty_compiler_name( , ); string ;

object ;

The compiler function is passed two parameters: the tag argument string - basically, everything from the function name until the ending delimiter, and the Smarty object. It's supposed to return the PHP code to be injected into the compiled template.

 

Example 16.6. A simple compiler function

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: compiler.tplheader.php
Type: compiler
Name: tplheader
Purpose: Output header containing the source file name and
the time it was compiled.
* -------------------------------------------------------------

*/

function smarty_compiler_tplheader($tag_arg, $smarty)

{

return "\necho '" . $smarty->_current_file . " compiled at " . date('Y-m-d H:M

}

?>

 

 

This function can be called from the template as:

 

 

 

{* this function gets executed at compile time only *}

{tplheader}

 

 

 

The resulting PHP code in the compiled template would be something like this:

 

 

 

<?php

echo 'index.tpl compiled at 2002-02-20 20:02';

?>

 

See also registerPlugin(), unregisterPlugin().

 

Prefilters/Postfilters

Prefilter and postfilter plugins are very similar in concept; where they differ is in the execution -- more precisely the time of their execution.

string smarty_prefilter_name( , ); string ;

object ;

 

Prefilters are used to process the source of the template immediately before compilation. The first parameter to the prefilter function is the template source, possibly modified by some other prefilters. The plugin is supposed to return the modified source. Note that this source is not saved anywhere, it is only used for compilation.

string smarty_postfilter_name( , ); string ;

object ;

 

Postfilters are used to process the compiled output of the template (the PHP code) immediately after the compilation is done but before the compiled template is saved to the filesystem. The first parameter to the postfilter function is the compiled template code, possibly modified by other postfilters. The plugin is supposed to return the modified version of this code.

 

Example 16.7. prefilter plugin

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: prefilter.pre01.php
Type: prefilter
Name: pre01
Purpose: Convert html tags to be lowercase.
* -------------------------------------------------------------

*/

function smarty_prefilter_pre01($source, $smarty)

{

return preg_replace('!<(\w+)[^>]+>!e', 'strtolower("$1")', $source);

}

?>

 

Example 16.8. postfilter plugin

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: postfilter.post01.php
Type: postfilter
Name: post01
Purpose: Output code that lists all current template vars.
* -------------------------------------------------------------

*/

function smarty_postfilter_post01($compiled, $smarty)

{

$compiled = "<pre>\n<?php print_r(\$this->getTemplateVars()); ?>\n</pre>" . return $compiled;

}

?>

 

 

 

See also registerFilter() and unregisterFilter().

 

Output Filters

Output filter plugins operate on a template's output, after the template is loaded and executed, but before the output is displayed.

string smarty_outputfilter_name( , ); string ;

object ;

 

The first parameter to the output filter function is the template output that needs to be processed, and   the second parameter is the instance of Smarty invoking the plugin. The plugin is supposed to do the processing and return the results.

 

Example 16.9. An output filter plugin

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: outputfilter.protect_email.php
Type: outputfilter
Name: protect_email
Purpose: Converts @ sign in email addresses to %40 as
a simple protection against spambots
* -------------------------------------------------------------

*/

function smarty_outputfilter_protect_email($output, $smarty)

{

return preg_replace('!(\S+)@([a-zA-Z0-9\.\-]+\.([a-zA-Z]{2,3}|[0-9]{1,3}))!', '$1%40$2', $output);

}

?>

 

 

 

See also registerFilter(), unregisterFilter().

 

Resources

Resource plugins are meant as a generic way of providing template sources or PHP script components to Smarty. Some examples of resources: databases, LDAP, shared memory, sockets, and so on.

 

There are a total of four functions that need to be registered for each type of resource. Every function will receive the requested resource as the first parameter and the Smarty object as the last parameter. The rest of parameters depend on the function.

bool smarty_resource_name_source( , , ); string ;

string ;

object ;

bool smarty_resource_name_timestamp( , , ); string ;

int ;

object ;

bool smarty_resource_name_secure( , ); string ;

object ;

 

bool smarty_resource_name_trusted( , );

 

 

string ;

object ;

 

The first function, source() is supposed to retrieve the resource. Its second parameter is a variable passed by reference where the result should be stored. The function is supposed to return TRUE if it was able to successfully retrieve the resource and FALSE otherwise.
 

The second function, timestamp() is supposed to retrieve the last modification time of the requested resource, as a UNIX timestamp. The second parameter is a variable passed by reference where the timestamp should be stored. The function is supposed to return TRUE if the timestamp could be succesfully determined, or FALSE otherwise.
 

The third function, secure()is supposed to return TRUE or FALSE, depending on whether the requested resource is secure or not. This function is used only for template resources but should still be defined.
 

The fourth function, trusted() is supposed to return TRUE or FALSE, depending on whether the requested resource is trusted or not. This function is used for only for PHP script components requested by {include_php} tag or {insert} tag with the attribute. However, it should still be defined even for template resources.
 

Example 16.10. resource plugin

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: resource.db.php
Type: resource
Name: db
Purpose: Fetches templates from a database
* -------------------------------------------------------------

*/

function smarty_resource_db_source($tpl_name, &$tpl_source, $smarty)

{

// do database call here to fetch your template,

// populating $tpl_source with actual template contents

$tpl_source = "This is the template text";

// return true on success, false to generate failure notification return true;

}

 

function smarty_resource_db_timestamp($tpl_name, &$tpl_timestamp, $smarty)

{

// do database call here to populate $tpl_timestamp

// with unix epoch time value of last template modification.

// This is used to determine if recompile is necessary.

$tpl_timestamp = time(); // this example will always recompile!

// return true on success, false to generate failure notification return true;

}

 

function smarty_resource_db_secure($tpl_name, $smarty)

{

// assume all templates are secure return true;

}

 

function smarty_resource_db_trusted($tpl_name, $smarty)

{

// not used for templates

}

?>

 

 

 

See also register_resource(), unregister_resource().

Inserts

Insert plugins are used to implement functions that are invoked by {insert} tags in the template.

 

string smarty_insert_name( , );

 

 

array ;

object ;

 

The first parameter to the function is an associative array of attributes passed to the insert.

 

The insert function is supposed to return the result which will be substituted in place of the {insert}

tag in the template.

 

Example 16.11. insert plugin

 

 

<?php

/*

Smarty plugin
* -------------------------------------------------------------

File: insert.time.php
Type: time
Name: time
Purpose: Inserts current date/time according to format
* -------------------------------------------------------------

*/

function smarty_insert_time($params, $smarty)

{

if (empty($params['format'])) {

$smarty->triggerError("insert time: missing 'format' parameter"); return;

}

return strftime($params['format']);

}

?>

 

Part IV. Appendixes

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

Table of Contents

Troubleshooting 260
Smarty/PHP errors 260

Tips & Tricks 262
Blank Variable Handling 262

Default Variable Handling 262

Passing variable title to header template 263

Dates 264

WAP/WML 265

Componentized Templates 267

Obfuscating E-mail Addresses 268

Resources 269
BUGS 270
Chapter 17. Troubleshooting

Smarty/PHP errors

Smarty can catch many errors such as missing tag attributes or malformed variable names. If this happens, you will see an error similar to the following:

 

Example 17.1. Smarty errors

 

 

Warning: Smarty: [in index.tpl line 4]: syntax error: unknown tag - '%blah' in /path/to/smarty/Smarty.class.php on line 1041

 

Fatal error: Smarty: [in index.tpl line 28]: syntax error: missing section name in /path/to/smarty/Smarty.class.php on line 1041

 

 

 

Smarty shows you the template name, the line number and the error. After that, the error consists of the actual line number in the Smarty class that the error occured.

 

There are certain errors that Smarty cannot catch, such as missing close tags. These types of errors usually end up in PHP compile-time parsing errors.

 

Example 17.2. PHP parsing errors

 

 

Parse error: parse error in /path/to/smarty/templates_c/index.tpl.php on line 75

 

 

 

When you encounter a PHP parsing error, the error line number will correspond to the compiled PHP script, NOT the template itself. Usually you can look at the template and spot the syntax error. Here are some common things to look for: missing close tags for {if}{/if} or {section}{/section} , or syntax of logic within an {if} tag. If you can't find the error, you might have to open the compiled PHP file and go to the line number to figure out where the corresponding error is in the template.

Troubleshooting

 

Example 17.3. Other common errors

 

 

Warning: Smarty error: unable to read resource: "index.tpl" in... or

Warning: Smarty error: unable to read resource: "site.conf" in...

 

 

The is incorrect, doesn't exist or the file index.tpl is not in the templates/
directory

 

A {config_load} function is within a template (or config_load() has been called) and either is incorrect, does not exist or site.conf is not in the directory.
 

 

Fatal error: Smarty error: the $compile_dir 'templates_c' does not exist, or is not a directory...

 

 

 

Either the is incorrectly set, the directory does not exist, or templates_c is a file and not a directory.
 

 

 

Fatal error: Smarty error: unable to write to $compile_dir '....

 

 

 

The is not writable by the web server. See the bottom of the installing smarty page for more about permissions.
 

 

 

Fatal error: Smarty error: the $cache_dir 'cache' does not exist, or is not a directory. in /..

 

 

 

This means that is enabled and either; the is incorrectly set, the directory does not exist, or cache/ is a file and not a directory.
 

 

Fatal error: Smarty error: unable to write to $cache_dir '/...

 

 

 

This means that is enabled and the is not writable by the web server. See the bottom of the installing smarty page for permissions.
 

See also debugging.

 

 

Chapter 18. Tips & Tricks

Blank Variable Handling

There may be times when you want to print a default value for an empty variable instead of printing nothing, such as printing &nbsp; so that html table backgrounds work properly. Many would use an {if} statement to handle this, but there is a shorthand way with Smarty, using the default variable modifier.

Note

“Undefined variable” errors will show if PHP xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx and a variable had not been assigned to Smarty.

 

Example 18.1. Printing &nbsp; when a variable is empty

 

 

{* the long way *}

{if $title eq ''} &nbsp;

{else}

{$title}

{/if}

 

{* the short way *}

{$title|default:'&nbsp;'}

 

 

 

See also default modifier and default variable handling.

Default Variable Handling

If a variable is used frequently throughout your templates, applying the default modifier every time it is mentioned can get a bit ugly. You can remedy this by assigning the variable its default value with the {assign} function.

 

Example 18.2. Assigning a template variable its default value

 

 

{* do this somewhere at the top of your template *}

{assign var='title' value=$title|default:'no title'}

 

{* if $title was empty, it now contains the value "no title" when you use it *}

{$title}

 

 

 

See also default modifier and blank variable handling.

 

Passing variable title to header template

When the majority of your templates use the same headers and footers, it is common to split those out into their own templates and {include} them. But what if the header needs to have a different title, depending on what page you are coming from? You can pass the title to the header as an attribute when it is included.

 

Example 18.3. Passing the title variable to the header template

mainpage.tpl - When the main page is drawn, the title of “Main Page” is passed to the header.tpl, and will subsequently be used as the title.

 

 

 

{include file='header.tpl' title='Main Page'}

{* template body goes here *}

{include file='footer.tpl'}

 

 

 

archives.tpl - When the archives page is drawn, the title will be “Archives”. Notice in the archive example, we are using a variable from the archives_page.conf file instead of a hard coded variable.

 

 

{config_load file='archive_page.conf'}

 

{include file='header.tpl' title=#archivePageTitle#}

{* template body goes here *}

{include file='footer.tpl'}

 

 

 

header.tpl - Notice that “Smarty News” is printed if the $title variable is not set, using the

default variable modifier.

 

 

<html>

<head>

<title>{$title|default:'Smarty News'}</title>

</head>

<body>

 

 

 

footer.tpl

 

 

 

</body>

</html>

 

Dates

As a rule of thumb, always pass dates to Smarty as timestamps [http://php.net/time]. This allows template designers to use the date_format modifier for full control over date formatting, and also makes it easy to compare dates if necessary.

 

Example 18.4. Using date_format

 

 

{$startDate|date_format}

 

 

 

This will output:

 

 

 

Jan 4, 2009

 

 

 

 

 

{$startDate|date_format:"%Y/%m/%d"}

 

 

 

This will output:

 

 

 

2009/01/04

 

 

 

Dates can be compared in the template by timestamps with:

 

 

 

{if $order_date < $invoice_date}

...do something..

{/if}

 

 

 

When using {html_select_date} in a template, the programmer will most likely want to convert the output from the form back into timestamp format. Here is a function to help you with that.

 

Example 18.5. Converting form date elements back to a timestamp

 

 

<?php

 

// this assumes your form elements are named

// startDate_Day, startDate_Month, startDate_Year

$startDate = makeTimeStamp($startDate_Year, $startDate_Month, $startDate_Day); function makeTimeStamp($year='', $month='', $day='')

{

if(empty($year)) {

$year = strftime('%Y');

}

if(empty($month)) {

$month = strftime('%m');

}

if(empty($day)) {

$day = strftime('%d');

}

 

return mktime(0, 0, 0, $month, $day, $year);

}

?>

 

 

 

See also {html_select_date}, {html_select_time}, date_format and ,

 

WAP/WML

WAP/WML templates require a php Content-Type header [http://php.net/header] to be passed along with the template. The easist way to do this would be to write a custom function that prints the header. If you are using caching, that won't work so we'll do it using the {insert} tag; remember {insert} tags are not cached! Be sure that there is nothing output to the browser before the template, or else the header may fail.

 

Example 18.6. Using {insert} to write a WML Content-Type header

 

 

<?php

 

// be sure apache is configure for the .wml extensions!

// put this function somewhere in your application, or in Smarty.addons.php function insert_header($params)

{

// this function expects $content argument if (empty($params['content'])) {

return;

}

header($params['content']); return;

}

 

?>

 

 

 

your Smarty template must begin with the insert tag :

 

 

 

{insert name=header content="Content-Type: text/vnd.wap.wml"}

 

<?xml version="1.0"?>

<!DOCTYPE wml PUBLIC "-//WAPFORUM//DTD WML 1.1//EN" "http://www.wapforum.org/DTD/w

 

<!-- begin new wml deck -->

<wml>

<!-- begin first card -->

<card>

<do type="accept">

<go href="#two"/>

</do>

<p>

Welcome to WAP with Smarty! Press OK to continue...

</p>

</card>

<!-- begin second card -->

<card id="two">

<p>

Pretty easy isn't it?

</p>

</card>

</wml>

 

Componentized Templates

Traditionally, programming templates into your applications goes as follows: First, you accumulate your variables within your PHP application, (maybe with database queries.) Then, you instantiate your Smarty object, assign() the variables and display() the template. So lets say for example we have a stock ticker on our template. We would collect the stock data in our application, then assign these variables in the template and display it. Now wouldn't it be nice if you could add this stock ticker to any application by merely including the template, and not worry about fetching the data up front?

 

You can do this by writing a custom plugin for fetching the content and assigning it to a template variable.

 

Example 18.7. componentized template

 

function.load_ticker.php - drop file in

 

 

<?php

 

// setup our function for fetching stock data function fetch_ticker($symbol)

{

// put logic here that fetches $ticker_info

// from some ticker resource return $ticker_info;

}

 

function smarty_function_load_ticker($params, $smarty)

{

// call the function

$ticker_info = fetch_ticker($params['symbol']);

 

// assign template variable

$smarty->assign($params['assign'], $ticker_info);

}

?>

 

 

 

index.tpl

 

 

 

{load_ticker symbol='SMARTY' assign='ticker'}

 

Stock Name: {$ticker.name} Stock Price: {$ticker.price}

 

 

 

See also {include_php}, {include} and {php}.

 

Obfuscating E-mail Addresses

Do you ever wonder how your email address gets on so many spam mailing lists? One way spammers collect email addresses is from web pages. To help combat this problem, you can make your email address show up in scrambled javascript in the HTML source, yet it it will look and work correctly in the browser. This is done with the {mailto} plugin.

 

Example 18.8. Example of template the Obfuscating an email address

 

 

<div id="contact">Send inquiries to

{mailto address=$EmailAddress encode='javascript' subject='Hello'}

</div>

 

Technical Note

This method isn't 100% foolproof. A spammer could conceivably program his e-mail collector to decode these values, but not likely.... hopefully..yet ... wheres that quantum computer :-?.

 

See also escape modifier and {mailto}.

 

Chapter 19. Resources

Smarty's homepage is located at http://www.smarty.net/

 

You can join the mailing list by sending an e-mail to ismarty-discussion- subscribe@googlegroups.com. An archive of the mailing list can be viewed at here [http:// groups.google.com/group/smarty-discussion]
 

Forums are at http://www.smarty.net/forums/
 

The wiki is located at http://smarty.incutio.com/
 

Join the chat at irc.freenode.net#smarty [http://smarty.incutio.com/]
 

FAQ's are here [http://smarty.incutio.com/?page=SmartyFrequentlyAskedQuestions] and here [http:// www.smarty.net/forums/viewforum.php?f=23]
 

Chapter 20. BUGS

Check the BUGS file that comes with the latest distribution of Smarty, or check the website.

The Application Level
Helpers
Helpers can be included by the controller, they are basically just files with functions.

One of this files included in the quantum framework is functions.

You can add a header-guard function wrapper to ensure that they are only defined once.

Example:

if (!function_exists('some_function'))
{
    /**
     * @return bool
     */
    function some_function()
    {
        return true;
    }
}
Default Available functions
Check the API docs for method signatures.

before_filter
qm_trigger_logout
datestamp
datetime_to_utc
xxhash
to_nicetime
quuid
qcsrf
gmp_base_convert
to_datestamp
to_us_date
to_world_date
base64_url_encode
base64_url_decode
get_request_param
get_post_param
has_request_param
has_post_param
redirect_post
redirect_to
pr
teapot
new_vt
fallback
halt
fuck
yesOrNo
yesOrNothing
wtf
string
qs
to_qs
qf
qform
new_locked_vt
is_vt
round_cents
dumpAndDie
humanize
remove_duplicates
to_password
logger
devlog
throwInvalidParametersIfEmpty
throwResourceNotFoundIfEmpty
is_positive
is_positive_and_below
qm_profiler_start
qm_profiler_stop
qm_profiler_enable
qm_profiler_disable
qm_profiler_html
throw_exception
is_closure
instance_of
append_config
array_add
array_build
array_divide
array_dot
array_except
array_fetch
array_first
array_last
array_flatten
array_forget
array_get
array_has
array_only
array_pluck
array_pull
array_set
array_where
camel_case
class_basename
class_uses_recursive
data_get
e
ends_with
head
last
object_get
preg_replace_sub
snake_case
starts_with
str_contains
str_finish
str_is
str_limit
str_random
str_replace_array
str_slug
ascii
charsArray
studly_case
title_case
trait_uses_recursive
value
with
studly
get
set
dot
first
forget
bcrypt
tap
dd
int8
uint8
int16
uint16
int32
uint32
int64
uint64
bin2bstr
bstr2bin
concat
concat_arr
add_dollar_sign
The Application Level
Events
Quantum provides an advanced architecture for registering and dispatching events.

Observing an event:
Basic usage:

Quantum\Events\EventsManager::getInstance()->addObserver($event_key, $listener, $callOnlyOnce);
Or by using the QM helper.

use Quantum\Events\Event;

QM::observe($eventKey, function(Event $event)
{
    var_dump($event->getData());
});
Or by using the global function helpers.

observe_event($eventKey, function(Event $event)
{
    var_dump($event->getData());
});
 

Any callable can be registered as a callback for an event.

Dispatching an event:
You can dispatch by using the QM helper.

QM::dispatchEvent("event_name");
Or by using the global function helper

dispatch_event("event_name");
 

 

Passing data to an event callback:
You can pass any kind of object, string or array every time you dispatch an event:

QM::dispatchEvent("test", new_vt(array("some" => "data" )));
QM::dispatchEvent("test", $this);
QM::dispatchEvent("test", "Some Text");
dispatch_event("event_name");
dispatch_event("event_name", $some_form_of_data);
And you can retrieve the data from the event object with the getData method.

Examples:

QM::observe("test", function(Event $event)
{
	echo $event->getData(); //this callback will be executed every time the "test" event is dispatched.
});

//The ApiController:monitor method will be called every time the test event is dispatched.
QM::events()->addControllerObserver("test", "ApiController", 'monitor'); 

//The teapot() function will be called every time the "test" event is dispatched.
observe_event("test", "teapot");

//Dispatch Event Once
QM::dispatchEvent("test");

//Dispatch twice.
dispatch_event("test");
You can dispatch and observe events from controllers, models, middlewares, apps, shared components, services, etc, as long as you pay attention to the application dispatch sequence you can create a very powerful architecture capable of interconnecting different application components.

The Event object:
An Event object will be passed to every subscribed callback.

object(Quantum\Events\Event)[46]
  private 'observers' => int 2
  public 'name' => string 'waka' (length=4)
  public 'data' => string 'choochoo' (length=8)
  public 'timestamp' => float 1600949711.2645
It contains the data property which will be set every time an event is dispatch, the count of other observers subscribed to this key, the name of the key and a timestamp in microtime as float.

You can retrieve the data from an event with the getData method from the receiving event.

Example:

observe_event('waka', function (Event $event) {
    $data = $event->getData();
});
ObserveOnce
Once a callback has been subscribed to an event it will be called every time the event is dispatched.

If you desire a method to only be called once you can use the observeOnce method or by setting the third parameter of the observe method to true.

QM::observeOnce($event_key, $listener);

QM::observe($event_key, $listener, true); //ObserveOnce
Controller methods as observers
Since controllers require to be constructed through the ControllerFactory interface we provide a specific service contract in order to be able to register them as listeners for events:

QM::events()->addControllerObserver($event_key, $controllerName, $controllerMethod, $callOnlyOnce = false);

//Global helper function:
observe_event_with_controller($event_key, $controllerName, $controllerMethod, $callOnlyOnce = false);
This will properly construct the ApiController and call its monitor method. You can define it to be called once by setting the $callOnlyOnce parameter to true.

Detach Event
In order to detach a callback from an event you can call directly the EventsManager Singleton like:

Quantum\Events\EventsManager::getInstance()->detach($event_key, $listener);
Since detaching event requires Reflection analysis is recommended if you only register the events that you actually need or by using the ObserveOnce mechanisms.

Controller-App Communication based on Events
You can communicate through  events from the Controller to the parent HostedApp by registering to events from both the App and the Controller.

Example:

If you declare observers from the HostedApp::init() call you can then call them from the ActiveController called method.

HostedApp:

public function init()
{
    QM::observe('test', [$this, 'some_method']);
}
Controller:

function some_controller_method()
{
	QM::dispatchEvent('test');
}
You can also send data from the App to the Controller by doing the same steps, for it you can use the

post_controller_dispatch
HostedApp method in order to send events back to a controller after it has been dispatched.

Core Events Dispatched
On every request the Quantum Runtime class dispatches automatically the following events for which you can subscribe to.

init 
pre_controller_construct 
pre_controller_dispatch 
post_controller_dispatch 
pre_render
post_render 
shutdown
init
Called after the current active app init method has been called.

pre_controller_construct
Called before the controller associated to a route is created

pre_controller_dispatch
Called before calling the active controller method associated to a route

post_controller_dispatch
Called after calling the active controller method associated to a route

pre_render
Called before Quantum\Output renders the current template or view

post_render
Called after Quantum\Output renders the current template or view

shutdown
Called before total program shutdown

 

 

 

 

The Application Level
Observers
Any Callable can be registered as an observer except Quantum\Controllers.

A PHP function is passed by its name as a string. Any built-in or user-defined function can be used, except language constructs such as: array(), echo, empty(), eval(), exit(), isset(), list(), print or unset().

A method of an instantiated object is passed as an array containing an object at index 0 and the method name at index 1. Accessing protected and private methods from within a class is allowed.

Static class methods can also be passed without instantiating an object of that class by passing the class name instead of an object at index 0. As of PHP 5.2.3, it is also possible to pass 'ClassName::methodName'.

Apart from common user-defined function, anonymous functions can also be passed to a callback parameter.

QM::observe("eventName", function($event, $data)
{

});

QM::observe("eventName", "function_to_call");

QM::observe("eventName", array($this, 'method_name'));

QM::observe("eventName", array($class, $method));

QM::observe("eventName", "SomeClass::callback");
If you want to register a Controller method as an observer you can do it through the addControllerObserver of the EventsManager, you can access it quickly through the QM::events() helper method.

QM::events()->addControllerObserver('event_name', $controllerName, $method, $shouldCallOnlyOnce);
This will make sure the controller gets properly created.

Arguments control
By default, all registered callbacks will be called with 2 arguments: an Event object, and a Data instance.

The Event Object passed looks like:

object(Quantum\Events\Event)
  private 'observers' => 
    object(Quantum\ValueTree)
      public '_properties' => 
        array (size=3)
          0 => 
            object(Quantum\Events\Observer)
              ...
          1 => 
            object(Quantum\Events\Observer)
              ...
          2 => 
            object(Quantum\Events\Observer)
              ...
      private '_isUnmutable' => boolean false
      private '_isLocked' => boolean false
  private 'properties' => 
    object(Quantum\ValueTree)
      public '_properties' => 
        array 
          empty
      private '_isUnmutable' => boolean false
      private '_isLocked' => boolean false
  public 'name' => string 'test' 
  public 'data' => null
The Event object contains a ValueTree with the Observers, the name of this Event and a Data property member that can be set by the third argument of the dispatchEvent method, it can be any kind of variable: a string, array, object, null, etc.

You can have fine control of the arguments passed to any event callback, by using the EventsManager addObserver directly. The Service Contract for this interface is:

public function addObserver($event_key, $listener, $callOnlyOnce = false, $shouldPassEvent = true, $shouldPassData = true) {};
$callOnlyOnce: This variable controls if the callback should only be called once when this event is dispatched.
$shouldPassEvent: This controls if the callback will receive the Event object.
$shouldPassData : This controls if the callback will receive the dispatched Event additional data.
QM::events()->addObserver('event_name', $controllerName, $method, $callOnlyOnce, $passEvent, $passData);

Short syntax: 

QM::observe('event_name', $controllerName, $method, $callOnlyOnce, $passEvent, $passData);
If you set both the shouldPassEvent and the shouldPassData arguments to false the callback will not receive any arguments when called.

 

The Application Level
Database Access
Environment.php
By configuring your local environment.php file you can setup multiple databases based on the current app or domain.

Working with databases
The Quantum Framework works great when used with specialized database management tools like Navicat, Workbench or Sequel Pro on Mac.

Native Database ORM
Quantum uses natively the PHPActiveRecord library, you can find more information about it on the Models page.

External Database ORM
Since Quantum uses Composer is pretty easily to plug other ORMs into it, support for other ORMs it's outside the scope of this document.

UUIDs vs Numerical IDs
It's preferable to use a UUID for resource identification than an auto-increment id. Every ActiveRecord model will get on save a v4 UUID if the table has a UUID column.

 

The Application Level
Cron Jobs
Quantum provides a mechanism for implementing Cron Jobs at the application level.

Cron.php
The cron.php file is located inside the etc/config folder of a hosted app.

In it, you can define an array of cron jobs, just like with routes.

Example:

return array
(
    array(
        'expression' => '*/3 * * * *',
        'class' => 'CronController',
        'method' => 'import_magento_orders',
        'allow_overlap' => '0',
        'enabled' => '1'
    ),

    array(
        'expression' => '*/3 * * * *',
        'class' => 'CronController',
        'method' => 'import_cstore_orders',
        'allow_overlap' => '0',
        'enabled' => '1'
    ),

    array(
        'expression' => '*/1 * * * *',
        'class' => 'CronController',
        'method' => 'send_transactional_emails',
        'allow_overlap' => '0',
        'enabled' => '1'
    )

);
The structure is pretty self explanatory, it contains all parameters for defining the frequency, the Controller handler method, if it can be overlapped and if it's enabled.

The elements of a cron job are:

expression: This is a regular cron expression for date.
class: This will be the name of the controller that should handle this cronjob.
method: The method inside this controller to call.
allow_overlap: Set to 1 to allow overlap, the default behavior is set by the 0 property which means that cron jobs won't overlap.
enabled: Set to 1 to enable, to 0 to disable.
App and Controller Bootstrap during Cron.
Every Cron Job is equal to a page request, this means that for every request the corresponding application will be booted before the controller method is dispatched.

In order to call the App native methods, they will be prefixed with the cli_ prefix.

This is the list of the methods that will be called during a successful cron job execution:

Please note that your controller must not stop execution by calling exit() or QM::shutdown() for the post-dispatch methods to work.

ActiveRecord and all the other components in Quantum will be available during a cron job execution, only the output will not be initialized.

App:cli_init;
App:cli_pre_controller_dispatch;

ActiveController::__cli_post_construct;
ActiveController::__cli_pre_dispatch;
ActiveController::active_method;
ActiveController::__cli_post_dispatch;

App:cli_post_controller_dispatch;
App:cli_shutdown;
The Application Level
The Shared Application Layer
In order to share models, controllers and other standard app components between HostedApps, Quantum provides the Shared layer application layer.

Located inside the apps folder in the Quantum framework, the shared directory looks almost like an app directory:

sharedlayer.png

In it, you can find the usual components of a HostedApp, controllers, models, filters, helpers, middlewares, services and templates.

These components are accessible to all apps, they are designed to contain entities like User, Account, Services, etc.

You can use namespacing to properly resolve your classes in case they have the same name as another entity outside the shared layer.

The Application Level
Webroot
The webroot directory located inside the quantum root folder contains the index.php that has to be served by your server.

webroot.png

Quantum requires mod_rewrite or similar, it uses a .htaccess file to properly resolve routes.

All your requests are served through index.php which creates the Quantum framework instance.

If you are using Apache make sure your htdocs directory points to the webroot folder.

All your static files should be located inside the static directory, this should contain your template files properly designated with their corresponding CSS, JS, etc.

staticresources.png

Please note that since we have a static folder you can't have a route that uses "static" as uri.

Custom Module Static Resources
For adding custom static resources for an isolated module:

Create a directory at

/webroot/static/modules/MODULENAME
Example:

modulesstatic.png

Inside this folder you can create any static folder for you js, css, images, etc.

The public resolver route that you have to link against in your templates should be:

/webroot/static/modules/MODULENAME/STATIC/
{module_dir('css/inside.js));

 

 

The Application Level
Logging
Quantum provides a native mechanism for creating logs through the Monolog library.

Log file location:
quantum/local/etc/logs
Logging:
Quantum provides the Quantum\Logger class which creates a default instance of Monolog, pushes a StreamHandler to write to files and logs to the appropriate file.

It is accessible through the QM helper or through the Quantum\Logger.

Log to info.log
Quantum\Logger::info("some message");

Log to dev.log
Quantum\Logger::dev("some message");

Log to errors.log
Quantum\Logger::error("some message");

Log to info.log
Quantum\Logger::info("some message");

Log to security.log
Quantum\Logger::security("some message");

Log to a custom .log file
Quantum\Logger::custom("some message", "filename");

Using the QM helper:

QM::logger()->info('some message');
QM::logger()->dev('some message');
QM::logger()->error('some message');
QM::logger()->security('some message');
QM::logger()->custom('some message', "filename");
Accessing Monolog Directly:
You can also interface directly to the monolog instance by using the createMonolog Logger method:

$monolog = Quantum\Logger::createMonolog($filename, $level);

Possible Levels:
Monolog\Logger::ERROR
Monolog\Logger::DEBUG
Monolog\Logger::INFO
Monolog\Logger::WARNING

Or you can just create directly:

$monolog = new Monolog\Logger($channel_name);
 

The Application Level
External Logging Services
Quantum interfaces with the Rollbar (http://rollbar.com/) log system.

All production errors are sent to it.

You can also post a custom message by using the ExternalErrorService class.

This is a shared sevice located in the shared/services folder.

Sending data to Rollbar:
ExternalErrorService::error($exception_message, $extra_data);
ExternalErrorService::info($exception_message, $extra_data);

$exception_message is a string describing the error.
$extra_data is an array of extra data to be sent to rollbar.
The Application Level
App Error Messages
Quantum provides a native mechanism to display customized error messages.

Quantum\Output::getInstance()->displayAppError('404');
Displays a 400.tpl template file located in:
quantum/apps/hosted/CurrentApp/templates/CurrentTemplate/errors/404.tpl

Quantum\Output::getInstance()->displayAppError('500');
Displays a 500.tpl template file located in:
quantum/apps/hosted/CurrentApp/templates/CurrentTemplate/errors/500.tpl

Where CurrentApp is the active app and CurrentTemplate is the active template.

You can also do it from the Controller:

$this->output->displayAppError('400');
$this->output->display404(); displays the 404.tpl in the current template

It will send the current http code accordingly too.
You can create custom error messages by adding the corresponding tpl file in the mentioned directory.

 

 

The Application Level
Api Error Messages
Quantum provides a native mechanism to display Json App Errors.

Quantum\ApiException::invalidRequest(); //Sends a 400 Bad Request header.

Quantum\ApiException::invalidSignedRequest(); //Sends a 400 Bad Request header.

Quantum\ApiException::accessDenied();

Quantum\ApiException::resourceNotFound();

Quantum\ApiException::applicationNotFound();

Quantum\ApiException::tokenNotFound();

Quantum\ApiException::applicationExceededDailyQuota();

Quantum\ApiException::invalidParameters();

Quantum\ApiException::invalidRedirectUrl();

Quantum\ApiException::domainsDontMatch();

Quantum\ApiException::iAmATeapot();

Quantum\ApiException::custom($error, $code, $description);

Quantum\ApiException::rateLimitReached();

Quantum\ApiException::sessionRateLimitReached();

Quantum\ApiException::invalidCSRF();

Quantum\ApiException::invalidCSRF();
Example Output from invalidRequest().
{"error":"invalid_request","error_description":"Invalid request, check the parameters provided","error_code":"400 Bad Request"}
The Application Level
Profiler
Quantum provides a profiler that you can implement to measure performance on any function call.

To enable the profiler use teleport:

./teleport enable-profiler

./teleport disable-profiler

To profile a function call:

qm_profiler_start('Class::method'); //You can use any string to identify this profiler, we recommend you use the ClassName and the method
qm_profiler_stop('Class::method'); //You must use the same string to stop this profiler.

Example:
qm_profiler_start("ValueTree::Creation");
$v = new Quantum\ValueTree();
qm_profiler_stop("ValueTree::Creation");
Profiler will be added to the bottom of the page automatically:

Example Output:
Memory usage: real: 6.25 MB, emalloc: 6.01 MB
Code Profiler	Time	Count	Emalloc	RealMem
Quantum::__construct	0.3317530155181885	1	3.55 MB	3.5 MB
Kernel::__construct	0.0328681468963623	1	574.8 KB	768 KB
Middleware::Quantum\Middleware\PrettyErrors	0.0170381069183350	1	451.43 KB	512 KB
Middleware::Quantum\Middleware\ValidateAllowedIps	0.0023241043090820	1	12.5 KB	0 B
Middleware::Quantum\Middleware\ValidateKernelRateLimit	0.0514910221099854	1	245.96 KB	256 KB
Middleware::Quantum\Middleware\MaintenanceMode	0.0344650745391846	1	15.95 KB	0 B
Middleware::Quantum\Middleware\ValidatePostSize	0.0030629634857178	1	48.73 KB	0 B
Middleware::Quantum\Middleware\ValidateCSRF	0.0202829837799072	1	313.98 KB	512 KB
setCSRF	0.0189819335937500	1	283.09 KB	256 KB
Middleware::Quantum\Middleware\ValidateAppStatus	0.0016100406646729	1	7.05 KB	0 B
Middleware::Quantum\Middleware\ValidateAppRateLimit	0.0389950275421143	1	16.7 KB	0 B
Middleware::Quantum\Middleware\ValidateAllowedCountries	0.0015149116516113	1	11.78 KB	0 B
Quantum::createApp	0.0923199653625488	1	418.4 KB	256 KB
HostedApp::runMiddlewares	0.0854320526123047	1	372.17 KB	256 KB
Middleware::ValidateAppAccess	0.0013508796691895	1	17.16 KB	0 B
Middleware::ValidateAppRoutes	0.0014028549194336	1	21.78 KB	0 B
Middleware::ValidateAppRoutesRateLimit	0.0312838554382324	1	21.21 KB	0 B
Middleware::ValidateRequestParameters	0.0511248111724854	1	306.34 KB	256 KB
Quantum::runControllerDispatch	0.0066330432891846	1	253.65 KB	256 KB
Quantum::createController	0.0061998367309570	1	249.34 KB	256 KB
Quantum::output	0.0000720024108887	1	288 B	0 B
The Application Level
Helper Functions
Quantum provides global helper php functions.

They are located inside

quantum/kernel/system/helpers/functions.php

They are protected by C style header guards to ensure no double includes.

It provides most of the laravel global helper functions as well as other quantum specific functions.

Available Functions:

 

The Application Level
HMVC Architecture
Example:

Quantum allows the creation of submodules with controller, models, views and helpers.

Modules are located in the following folders:

App Modules:

/quantum/apps/hosted/ACTIVE_APP/modules
Shared Modules:

/quantum/apps/shared/modules
You can override any class of a Shared Module by creating a replacement Module and the class you want to override following the same folder structure than the shared module has into the local app modules directory.

An example module is located inside the modules folder, it is located in the example_module directory.

A Module can contain any number of controllers that can be tied to all routes in a HostedApp.

It inherits from Quantum\HMVC\Module:

ExampleModule:
<?php

namespace ExampleModule;

/**
 * Class ExampleModule
 * @package ExampleModule
 */
class ExampleModule extends \Quantum\HMVC\Module
{

    /**
     * @var Helper
     */
    public $helper;


    /**
     * ExampleModule constructor.
     */
    public function __construct()
    {
        parent::__construct();

        $this->helper = new Helper();

        qs('My name is: '.$this->helper->getConfig()->get('name'))->render();
        qs('My version is: '.$this->helper->getConfig()->get('version'))->render();
    }


    /**
     *
     */
    public function someMethod()
    {
        qs('ExampleModule::someMethod')->render();

        $this->helper->ruleTheWorld();
    }


    public function launchController()
    {
        \Quantum\ControllerFactory::create('ExampleModule\ExampleModuleController')->index();
    }


}
It contains a Helper file located in the helpers directory, it is injected in the module at construct.

ExampleModule Helper:

<?php


namespace ExampleModule;

class Helper extends \Quantum\HMVC\Helper
{

    public function __construct()
    {
        parent::__construct();

        qs('Hello world i am a module helper')->render();
    }

    function ruleTheWorld()
    {
        qs($this->getConfig()->get('name').' helper will rule the world')->render();
    }


}
You can connect a custom module controller directly into a HostedApp Route by setting a controller as the active controller.

array(

    'uri' => '/plugin',
    'controller' => 'ExampleModule\ExampleModule',
    'method' => 'index',
    'session_rate_limit' => '5600',
    'session_rate_limit_time' => '3600',
    'rate_limit' => '3000',
    'rate_limit_time' => '3600',
    'csrf_check_enabled' => '1',
    'http_request_methods' => 'GET',
    'min_access_level' => 'registered',
),
Or you can launch a module inside an existing app controller route, this module can then launch another controller.

Example: TestsController.php::plugin, route is /tests/plugin at main admin app.

function plugin()
{
    //$controller = \Quantum\ControllerFactory::create('ExampleModule\ExampleModuleController')->index();

    $module = new ExampleModule\ExampleModule();
    $module->launchController();
}
For an easy start you can duplicate the example module and change the namespace and class names, then change the config files and connect to a route inside an app.

Basic Folder Architecture:
hmvc.png

Modules contain facilities for accessing the request object and the output object getOutput(), getRequest();

The example module can be accessed at:

Existing route http://clubhub.localhost/tests/plugin 
As a new route: http://clubhub.localhost/plugin

Modules Registry
Any module has to be registered in the modules configuration file located at:

quantum/local/config/modules.php

<?php

return [
    'PaymentGateway' => [
        'directory' => 'payment_gateway'
    ],

    'ExampleModule' => [
        'directory' => 'example_module'
    ]
];
You must define the namespace and the directory, use the example and replace the appropriate files.

All you classes must be inside the same defined namespace.
The directory must be inside the modules folder.
Module Configuration
A module must contain a config.php, this is to pass static configuration variables to the main module, it returns a Quantum\Valuetree.

In the example module a helper is injected during construction, this inherits from Quantum\HMVC\Helper which contains a method names getConfig();

/**
 * ExampleModule constructor.
 */
public function __construct()
{
    parent::__construct();

    $this->helper = new Helper();

    qs('My name is: '.$this->helper->getConfig()->get('name'))->render();
    qs('My version is: '.$this->helper->getConfig()->get('version'))->render();
}
At runtime the module looks for classes inside the directory folder related to this namespace.

 

The Application Level
Migrations
Quantum integrates the Phinx library for dealing with database migrations.

You can browse the complete Phinx docs at: http://docs.phinx.org/en/latest/

To generate a migration in Quantum you have to use teleport:

Creating a migration
./teleport migration name=MigrationName
Migration folder locations
The above command will generate a migration at:

quantum/local/etc/migrations
Migration file name is  in the format YYYYMMDDHHMMSS_my_new_migration.php, where the first 14 characters are replaced with the current timestamp down to the second.

Quantum uses Phinx which automatically creates a skeleton migration file with a single method:

<?php

use Phinx\Migration\AbstractMigration;

class MyNewMigration extends AbstractMigration
{
    /**
     * Change Method.
     *
     * Write your reversible migrations using this method.
     *
     * More information on writing migrations is available here:
     * http://docs.phinx.org/en/latest/migrations.html#the-abstractmigration-class
     *
     * The following commands can be used in this method and Phinx will
     * automatically reverse them when rolling back:
     *
     *    createTable
     *    renameTable
     *    addColumn
     *    renameColumn
     *    addIndex
     *    addForeignKey
     *
     */
    public function change()
    {

    }
}
All Phinx migrations extend from the AbstractMigration class. This class provides the necessary support to create your database migrations. Database migrations can transform your database in many ways, such as creating new tables, inserting rows, adding indexes and modifying columns.

The Change Method
Phinx 0.2.0 introduced a new feature called reversible migrations. This feature has now become the default migration method. With reversible migrations, you only need to define the up logic, and Phinx can figure out how to migrate down automatically for you. For example:

<?php

use Phinx\Migration\AbstractMigration;

class CreateUserLoginsTable extends AbstractMigration
{
    /**
     * Change Method.
     *
     * More information on this method is available here:
     * http://docs.phinx.org/en/latest/migrations.html#the-change-method
     *
     * Uncomment this method if you would like to use it.
     */
    public function change()
    {
        // create the table
        $table = $this->table('user_logins');
        $table->addColumn('user_id', 'integer')
              ->addColumn('created', 'datetime')
              ->create();
    }

    /**
     * Migrate Up.
     */
    public function up()
    {

    }

    /**
     * Migrate Down.
     */
    public function down()
    {

    }
}
Executing Migrations
You can execute production or testing environment migrations by using the env parameter with either production or testing strings.

./teleport migrate //defaults to development
./teleport migrate env=production
./teleport migrate env=testing
Rollback Migrations
./teleport rollback-migration //defaults to development
./teleport rollback-migration env=production
./teleport rollback-migration env=testing
The rollback parameter will rollback your migrations in order they were executed, so in case that you have run 3 migrations, and run a rollback only the last migration will be rollback, in order to rollback the other 2 you will have to run this command twice.

 

The Application Level
Single or Multi App Setup
Quantum is able to handle any number of individual HostedApps with their respective controllers, models, views and modules.

One App Multiple Environments
By defining the hosted app configuration on config/apps.php an app is located by the framework based on the default kernel app or by the multi app setup, then in order to properly load the correct environment (db, redis, etc) it uses the full domain defined in environment.php

Single App Mode

Quantum provides the single app mode in which a default app is served by the framework.

You define the default_app in /config/config.php

$QUANTUM_KERNEL_CONFIG = array(

    'default_app' => 'quantum-dev'
);
 

Multi App Mode
In order to handle multiple apps Quantum uses the domain from whey are being called to automatically bootstrap the correct Hosted App and Environment. 

To enable multi app mode first remove the default_app array key from the main config.php

Quantum AutoLoader will use the subdomain value as URI fragment (right until the first dot ".") to try to find a config for an app based on it.

Example:

quantum-dev.localhost will attempt lo load an App with a URI defined in apps.php of quantum-dev

Fallback App Config for Multi App Setup
If no app is found through the subdomain/domain method a third attempt will be made to load an app config based on a URI defined in the main config.php with the array key: fallback_app.

Example:

$QUANTUM_KERNEL_CONFIG = array(

    'fallback_app' => 'quantum-dev'
);
Teleport Default App
You can also define the default app when launching the Teleport Development Server:

./teleport start-server app=quantum-dev
This will load before any other AppConfigLoad Handlers making it the easiest way to test multiple apps through Teleport

The parameter passed with the app='' key should be a URI fragment found in an App Config declaration in apps.php

 

 

The Application Level
Cache
Quantum provides a comprehensive cache mechanism.

Cache module is located at:

quantum > system > modules > cache

The following cache backends are supported:

APC
Database
Eaccelerator
Encrypted Files
Compressed Serialized Files
Memcache
MongoDB
Redis
Xcache
The default cache backend is 'files' which defaults to compressed serialized files.

Setting up the default cache backend
To set the default cache backend you must set in your environment.php the key cache_backend to one of the following:

apc
db
eaccelerator
encrypted
files
memcache
mongodb
redis
xcache
Example:

'cache_backend' => 'redis'
Redis Configuration
To use redis you must define the following parameters in your environment.php file

'redis_host' => '127.0.0.1',
'redis_port' => '6379',
'redis_password' => 'password',
'redis_persistent' => '1',
'redis_scheme' => 'tcp',
Memcache Configuration
To use memcache you must define the following parameters in your environment.php file

'memcache_host' => '127.0.0.1',
'memcache_port' => '11211',
APC Configuration
To use apc you must enable the apc extension in your php configuration.

Eaccelerator Configuration
To use eaccelerator you must enable the eaccelerator extension in your php configuration.

Xcache Configuration
To use xcache you must enable the xcache extension in your php configuration.

Database Configuration
To use the database cache you must create a table called cache_items and make sure that the provided class: CacheItem is in the shared models folder.

Example table:

CREATE TABLE `cache_items` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `key` varchar(255) DEFAULT NULL,
  `data` mediumtext,
  `expiration` int(11) DEFAULT NULL,
  `uuid` text,
  `created_at` datetime DEFAULT NULL,
  `updated_at` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;
Files Cache Configuration
To use the files and encrypted files cache the cache folder must be writable. (quantum/local/var/cache)

Cache usage examples:
Once you have defined your cache backend you can use the Cache facade to operate the cache:

Setting a value:

Quantum\Cache::set($key, $data, $expiration);

Expiration is the number of seconds to keep this key or 0 to persist.
Getting a value

Quantum\Cache::get($key)
Checking if a value is stored

Quantum\Cache::has($someVar);
Increment a counter

Quantum\Cache::increment($key, 10);
Decrement a counter

Quantum\Cache::decrement($key, 100);
Get a value, if it is not found run a callback to set this value and return it:

Quantum\Cache::get($key, function()
{
    return 15;
})
Set a value if not found provided by a callback

Quantum\Cache::setDeferred($key, function()
{
    return 11;
})
Flush the cache:

Quantum\Cache::flush();
Delete an entry:

Quantum\Cache::delete($key);
Using different cache storages at the same time:

Quantum\Cache::storage('files')->set($key, $var);
Quantum\Cache::storage('redis')->set($key, $var);
Quantum\Cache::storage('memcache')->get($key);
Quantum\Cache::storage('encrypted')->flush();
Get the Service provider:

Cache::getProvider();

This returns an instance of \Quantum\Cache\ServiceProvider.

You can get the current default storage by calling getProvider()->getStorage(), this will return the current Cache Backend Storage.
Changing the cache backend:

You can change the active cache backend by calling it with one of the previous defined backend strings.

Quantum\Cache::setBackend($backend);
Every time the cache backend is set an event will be dispatched, you can observe this event by setting up an observer into the key Quantum\Cache\ServiceProvider::BackendChangeEvent.

You can use this event to flush the cache or do any other additional operations.

Example:

QM::observe(\Quantum\Cache\ServiceProvider::BackendChangeEvent, function ()
{
    halt();
});
Cache Api:
Cache::set ($key, $var, $expiration=0);
Cache::setDeferred ($key, $callback);
Cache::setWithCallback ($key, $callback);
Cache::get ($key, $fallback=null);
Cache::replace ($key, $var);
Cache::delete ($key);
Cache::has ($key);
Cache::flush ();
Cache::setParams ($items);
Cache::useRedis ();
Cache::useMemcache ();
Cache::useFiles ();
Cache::useEncryptedFiles ();
Cache::useAPC ();
Cache::useEaccelerator ();
Cache::useDatabase ();
Cache::useMongoDB ();
Cache::setDriver ($driver);
Cache::increment ($key, $offset=1, $initial_value=0, $expiry=0);
Cache::decrement ($key, $offset=1, $initial_value=0, $expiry=0);
Cache::incrementWithCallback ($key, $callback);
Cache::decrementWithCallback ($key, $callback);
Cache::getProvider ();
Cache::storage ($driver);
For advanced usage please check the Quantum\Cache and Cache\ServiceProvider api docs, as well as the individual Quantum\Cache\Backends.

Events
Quantum dispatches a number of events when the cache is initialized, when the backend changes, and when it is flushed.

You can subscribe to this events like:

QM::observe(\Quantum\Cache\ServiceProvider::BackendInitEvent, function ($event)
{
    qs($event->getData())->render(); //cache type like: apc,redis,memcache,etc
});

QM::observe(\Quantum\Cache\ServiceProvider::BackendChangeEvent, function ($event)
{
    qs($event->getData())->render();
});

QM::observe(\Quantum\Cache\ServiceProvider::BackendFlushEvent, function ($event)
{
    qs($event->getData())->render();
});
Setting the Cache-Control header into the response
Quantum provides the SetRouteCacheHeader Shared Middleware that allows to set on a Route the Cache-Control maxage and s-maxage header.

To set them, add to your route:

'http_cache_maxage' => '86400', //integer, seconds
'http_shared_cache_maxage' => '31536000', //integer, seconds
Then execute the middleware in your app or controller.

$this->runMiddlewares([SetRouteCacheHeader::class]);
This will add the following header to the route response.

Cache-Control: public, must-revalidate, max-age=86400, s-maxage= 31536000
You can also leave empty the http_shared_cache_maxage key and only set http_cache_maxage, this translates into the following header added into the response:

Cache-Control: public, must-revalidate, max-age=86400
 

 

 

 

The Application Level
Cross-Origin Resource Sharing (CORS)
Quantum provides a native mechanism for handling CORS Requests. It is implemented in the CorsHandler shared middleware.

CorsHandler will add the proper CORS headers to the responses of your Quantum App. It will also deny invalid requests.

For more infomation about CORS, see the Mozilla CORS documentation.

This package supports preflight requests and is easily configurable through the Route declaration.

Using CorsHandler
1. Register the middleware in your App::init method.

$this->runMiddlewares([CorsHandler::class]);
2. Set in your route the following key:

'cors_enabled' => '1',
Now your Routes should get appropriate CORS headers. Preflight requests will be handled as well. If a request comes in that is not allowed, Quantum will return a 403 response.

The default configuration of this package allows all requests from any origin (denoted as '*').

Preflight Requests
In order for CorsHandler to properly serve Preflight Requests, your Request must:

Be an 'OPTIONS' http request.
Contain the 'Origin' Header
Contain the 'Access-Control-Request-Method' Header
Quantum will return the proper response.

Example preflight response:

HTTP/1.1 204 No Content
Host: localhost:6890
Date: Fri, 27 Dec 2019 17:04:24 +0000
Connection: close
X-Powered-By: PHP/7.1.23
Cache-Control: public, must-revalidate, max-age=86400, s-maxage= 31536000
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: HEAD, GET, POST, PUT, PATCH, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Auth-Token, Origin, Authorization, X-Requested-With, Accept
Access-Control-Allow-Origin: *
Access-Control-Max-Age: 86400
Content-Length: 0
Content-type: text/html; charset=UTF-8
Cors Enabled Responses
The following is an example of a GET Response with CorsHandler enabled on a route,

CorsHandler will only send headers if the Origin Header is set in the incoming request and it must be different from the value from Request::getSchemeAndHttpHost().

HTTP/1.1 200 OK
Host: localhost:6890
Date: Fri, 27 Dec 2019 17:05:04 +0000
Connection: close
X-Powered-By: PHP/7.1.23
Cache-Control: public, must-revalidate, max-age=86400, s-maxage= 31536000
Access-Control-Allow-Credentials: true
Access-Control-Allow-Origin: *
Access-Control-Expose-Headers: Cache-Control, Content-Language, Content-Type, Expires, Last-Modified, Pragma
Content-type: text/html; charset=UTF-8

Hello World!
CorsHandler Configuration.
CorsHandler allows for extensive configuration through the Route declaration.

All settings are optional, so you can change only the values you need.

The following are the route setting key with the default values:

'cors_enabled' => '1',
'cors_allow_credentials' => '1',
'cors_allowed_methods' => 'HEAD, GET, POST, PUT, PATCH, DELETE, OPTIONS',
'cors_allowed_headers' => 'Content-Type, X-Auth-Token, Origin, Authorization, X-Requested-With, Accept',
'cors_allowed_origins' => '*',
'cors_expose_headers' => 'Cache-Control, Content-Language, Content-Type, Expires, Last-Modified, Pragma',
'cors_denied_response_message' => 'Denied CORS Request',
'cors_denied_response_status_code' => '403',
'cors_max_age' => 86400
All Settings:
cors_enabled: Set to 1 to enable, 0 to disable.
cors_allow_credentials Set to 1 to enable, 0 to disable, when enabled it will add the header Access-Control-Allow-Credentials: true
cors_allowed_methods: A comma separated list of accepted http methods for this route.
cors_allowed_headers: A comma separated list of accepted http headers for this route.
cors_allowed_origins: A comma separated list of accepted hosts for this route, it can also be set to *(all)
cors_expose_headers: A comma separated list of headers this route should expose.
cors_denied_response_message: The message displayed by the QuantumException thrown when a request is denied.
cors_denied_response_status_code: The  http code displayed by the QuantumException thrown when a request is denied. (integer)
cors_max_age: Preflight request will respond with value for the max age header. (integer) : seconds.
 

 

 

 

The Application Level
Responses (PSR7 Implementation)
Quantum implements the PSR7 Response Interfaces through the Quantum Psr7 module.

Responses are automatically handled when returned from a Controller Route method.

View Responses (Smarty Template Engine)
If you return nothing or null from a controller method, quantum will assume that you are trying to render a Quantum View, for this you need to set the template from the Controller Route Method:

Example: (IndexController@index)

$this->setTemplate('default');
This will try to render a view named index.tpl from the index views folder.

Regular Responses
The simplest response you can return from a controller is a string response.

/**
    * Public: index
   */
   public function index()
   {
       return "Hello World";
   }
Quantum will properly generate a PSR7 response automatically.

In addition to returning strings from your controller methods, you may also return arrays and objects.

The framework will automatically convert the array/object into a JSON response:

/**
    * Public: index
   */
   public function index()
   {
       return ['var' => 'foo'];
   }
Json Responses
You can also return Json, this will be sent as a Psr7\Response\JsonResponse

XML Responses
You can also return XML, this will be sent as a Psr7\Response\XmlResponse

Html Responses
You can also return Html, this will be sent as a Psr7\Response\HtmlReponse

Redirect Responses
You can return a url as a string, Quantum will generate a proper RedirectResponse or you can call the redirect() global helper function to create it similarly.

From your Controller Route Method you can return:

return redirect('http://google.com');
or
return 'http://google.com';
Response Objects
Typically, you won't just be returning simple strings or arrays from your route actions. Instead, you will be returning full Psr7\Response objects

Returning a full Response instance allows you to customize the response's HTTP status code and headers. A Response instance inherits from the Quantum\Psr7\Response class, which provides a variety of methods for building HTTP responses:

For this you can call the response() helper function or call directly ResponseFactory:\Quantum\Psr7\ResponseFactory::fromVariableData($contents, $status, $headers);

/**
     * Public: index
    */
    public function index()
    {
		return response(["var" => 1])->withHeader('Content-Type', 'text/plain');
    }
ResponseFactory
You can also call \Quantum\Psr7\ResponseFactory directly,  it contains methods for creating all types of responses.

You can also access it from a controller since it is injected in it, you can call it like

$this->responseFactory()->json(), or ->xml, ->empty, -> html, etc.

Please note that Responses are immutable, for more information see the PSR7 spec, the Quantum PHPDocs and Doxygen auto generated documentation located at quantum/extras/phpdocs/api/namespaces/Quantum.Psr7.html, if not present generate it with teleport:./teleport all-docs

Generating Responses from Outside a Controller.
You can also create and emit a response from anywhere in the Quantum System including Models, Middlewares, etc.

Ex:

$response = Quantum\Psr7\ResponseFactory::json(['data' => 'var']);
or
$response = Quantum\Psr7\ResponseFactory::empty();
or
$response = response('hello');

Send the response to client.
$response->emit();

or 

$response->stream(); 
Manipulating the Response
Use the response object to add headers and provide content for the response. Writing to the body does not create a state change in the response, so it can be done without capturing the return value. Manipulating headers does, however.

$response = new Quantum\Psr7\Response();

// Write to the response body:
$response->getBody()->write("some content\n");

// Multiple calls to write() append:
$response->getBody()->write("more content\n"); // now "some content\nmore content\n"

// Add headers
// Note: headers do not need to be added before data is written to the body!
$response = $response
    ->withHeader('Content-Type', 'text/plain')
    ->withAddedHeader('X-Show-Something', 'something')
Factories
PSR-17 defines factory interfaces for creating PSR-7 instances. Quantum supplies implementations of each as follows:

Quantum\Psr7\RequestFactory
Quantum\Psr7\ResponseFactory
Quantum\Psr7\ServerRequestFactory
Quantum\Psr7\StreamFactory
Quantum\Psr7\UploadedFileFactory
Quantum\Psr7\UriFactory
The ServerRequestFactory continues to define the static method fromGlobals(), but also serves as a PSR-17 implementation.

These classes may be used as described in the specification document for the purpose of creating PSR7 instances that fulfill PSR-7 typehints.

Responses Explained
When developing server-side applications, the message type you're most likely to create manually is the response. In such cases, the standard signature can be an obstacle to usability. Let's review:

namespace Quantum\Psr7;

use Psr\Http\Message\ResponseInterface;

class Response implements ResponseInterface
{
	public function __construct($body = 'php://temp', $status = 200, array $headers = []);
}
 

Some standard use cases, however, make this un-wieldy:

Returning a response containing HTML; in this case, you likely want to provide the HTML to the constructor, not a stream with the HTML injected.
Returning a response containing JSON; in this case, you likely want to provide the data to serialize to JSON, not a stream containing serialized JSON.
Returning a response with no content; in this case, you don't want to bother with the body at all.
Returning a redirect response; in this case, you likely just want to specify the target for the Location header, and optionally the status code.
Quantum PSR7 offers several custom response types for simplifying these common tasks.
Text Responses
Quantum\Psr7\Response\TextResponse creates a plain text response. It sets the Content-Type header to text/plain by default:

$response = new Quantum\Psr7\Response\TextResponse('Hello world!');
The constructor accepts two additional arguments: a status code and an array of headers.

$response = new Quantum\Psr7\Response\TextResponse(
$text,
200,
['Content-Type' => ['text/csv']]
);
 

HTML Responses
Quantum\Psr7\Response\HtmlResponse allows specifying HTML as a payload, and sets the Content-Type header to text/html by default:

$response = new Quantum\Psr7\Response\HtmlResponse($htmlContent);

The constructor allows passing two additional arguments: a status code, and an array of headers. These allow you to further seed the initial state of the response, as well as to override the Content-Type header if desired:

$response = new Quantum\Psr7\Response\HtmlResponse(
$htmlContent,
200,
['Content-Type' => ['application/xhtml+xml']]
);
 

Headers must be in the same format as you would provide to the Response constructor.

XML Responses
Quantum\Psr7\Response\XmlResponse allows specifying XML as a payload, and sets the Content-Type header to application/xml by default:

$response = new Quantum\Psr7\Response\XmlResponse($xml);

The constructor allows passing two additional arguments: a status code, and an array of headers. These allow you to further seed the initial state of the response, as well as to override the Content-Type header if desired:

Headers must be in the same format as you would provide to the Response constructor.

JSON Responses

Quantum\Psr7\Response\JsonResponse accepts a data structure to convert to JSON, and sets the Content-Type header to application/json:

$response = new Quantum\Psr7\Response\JsonResponse($data);
 

If providing an object, we recommend implementing JsonSerializable to ensure your object is correctly serialized.

Just like the HtmlResponse, the JsonResponse allows passing two additional arguments — a status code, and an array of headers — to allow you to further seed the initial state of the response:

$response = new Quantum\Psr7\Response\JsonResponse($data,200,['Content-Type' => ['application/hal+json']]);
 

Finally, JsonResponse allows a fourth optional argument, the flags to provide to json_encode().

By default, these are set to JSON_HEX_TAG | JSON_HEX_APOS | JSON_HEX_AMP | JSON_HEX_QUOT (integer 15), providing RFC 4627 compliant JSON capable of embedding in HTML. If you want to specify a different set of flags, use the fourth constructor argument:

$response = new Quantum\Psr7\Response\JsonResponse($data,200,[],JSON_PRETTY_PRINT | JSON_HEX_TAG | JSON_HEX_APOS | JSON_HEX_AMP | JSON_HEX_QUOT);
 

Empty Responses
Many API actions allow returning empty responses:

201 Created responses are often empty, and only include a Link or Location header pointing to the newly created resource.
202 Accepted responses are typically empty, indicating that the new entity has been received, but not yet processed.
204 No Content responses are, by definition, empty, and often used as a success response when deleting an entity.
Quantum\Psr7\Response\EmptyResponse is a Quantum\Psr7\Response extension that, by default, returns an empty response with a 204 status. Its constructor allows passing the status and headers only:
namespace Quantum\Psr7\Response;

use Quantum\Psr7\Response;

class EmptyResponse extends Response
{
	public function __construct($status = 204, array $headers = []);
}
An empty, read-only body is injected at instantiation, ensuring no write operations are possible on the response. Usage is typically one of the following forms:

use Quantum\Psr7\Response\EmptyResponse;

// Basic 204 response:
$response = new EmptyResponse();

// 201 response with location header:
$response = new EmptyResponse(201, [
'Location' => [ $url ],
]);

// Alternately, set the header after instantiation:

$response = (new EmptyResponse(201))->withHeader('Location', $url);

Redirects
Quantum\Psr7\Response\RedirectResponse is a Quantum\Psr7\Response extension for producing redirect responses. The only required argument is a URI, which may be provided as either a string or Psr\Http\Message\UriInterface instance. By default, the status 302 is used, and no other headers are produced; you may alter these via the additional optional arguments:

namespace Quantum\Psr7\Response;

use Quantum\Psr7\Response;

class RedirectResponse extends Response
{
	public function __construct($uri, $status = 302, array $headers = []);
}
 

Typical usage is:

use Quantum\Psr7\Response\RedirectResponse;

// 302 redirect:
$response = new RedirectResponse('/user/login');

// 301 redirect:
$response = new RedirectResponse('/user/login', 301);

// using a URI instance (e.g., by altering the request URI instance)
$uri = $request->getUri();
$response = new RedirectResponse($uri->withPath('/login'));
Creating custom Responses
PHP allows constructor overloading. What this means is that constructors of extending classes can define completely different argument sets without conflicting with the parent implementation. Considering that most custom response types do not need to change internal functionality, but instead focus on user experience (i.e., simplifying instantiation), this fact can be leveraged to create your custom types.

The general pattern will be something like this:

use Quantum\Psr7\Response;

class MyCustomResponse extends Response
{
public function __construct($data, $status = 200, array $headers = [])
{
// - Do something with $data, and create a Stream for the body (if necessary).
// - Maybe set some default headers.

parent::__construct($body, $status, $headers);
}
}
 

Note the call to parent::__construct(). This is particularly relevant, as the implementation at the time of writing has all class properties marked as private, making them inaccessible to extensions; this is done to protect encapsulation and ensure consistency of operations between instances.

If you don't want to go the extension route (perhaps you don't want another ResponseInterface implementation within your object graph) you can instead create a factory. As an example:

$plainTextResponse = function ($text, $status = 200, array $headers = []) 
{
	$response = new Quantum\Psr7\Response('php://temp', $status, $headers);
	$response->getBody()->write($text);
	if (! $response->hasHeader('Content-Type')) {
		$response = $response->withHeader('Content-Type', 'text/plain');
	}
	return $response;
};

$response = $plainTextResponse('Hello, world!');
Quantum recommends following the semantic of providing the status and headers as the final two arguments for any factory or custom response extensions.

Serialization
String
At times, it's useful to either create a string representation of a message (serialization), or to cast a string or stream message to an object (deserialization). This package provides features for this in Quantum\Psr7\Request\Serializer and Quantum\Psr7\Response\Serializer; each provides the following static methods:

fromString($message) will create either a Request or Response instance (based on the serializer used) from the string message.
fromStream(Psr\Http\Message\StreamInterface $stream) will create either a Request or Response instance (based on the serializer used) from the provided stream.
toString(Psr\Http\Message\RequestInterface|Psr\Http\Message\ResponseInterface $message) will create either a string from the provided message.
The deserialization methods (from*()) will raise exceptions if errors occur while parsing the message. The serialization methods (toString()) will raise exceptions if required data for serialization is not present in the message instance.

Array
This package also provides features for array serialization using Quantum\Psr7\Request\ArraySerializer and Quantum\Psr7\Response\ArraySerializer; each provides the following static methods:

fromArray(array $message) will create either a Request or Response instance (based on the serializer used) from the array message.
toArray(Psr\Http\Message\RequestInterface|Psr\Http\Message\ResponseInterface $message) will create an array from the provided message.
The deserialization methods (fromArray()) will raise exceptions if errors occur while parsing the message.

Request Message
Quantum\Psr7\Request implements Psr\Http\Message\RequestInterface, and is intended for client-side requests. It includes the following methods:

class Request
{
    public function __construct(
        $uri = null,
        $method = null,
        $body = 'php://memory',
        array $headers = []
    );

    // See psr/http-message's RequestInterface for other methods
}
Requests are immutable. Any methods that would change state — those prefixed with with and without — all return a new instance with the changes requested.

ServerRequest Message
For server-side applications, Quantum\Psr7\ServerRequest implements Psr\Http\Message\ServerRequestInterface, which provides access to the elements of an HTTP request, as well as uniform access to the various elements of incoming data. The methods included are:

class ServerRequest
{
    public function __construct(
        array $serverParams = [],
        array $fileParams = [],
        $uri = null,
        $method = null,
        $body = 'php://input',
        array $headers = []
    );

    // See psr/http-message's ServerRequestInterface for other methods.
}
The ServerRequest is immutable. Any methods that would change state — those prefixed with with and without — all return a new instance with the changes requested. Server parameters are considered completely immutable, however, as they cannot be recalculated, and, rather, is a source for other values.

Response Message
Quantum\Psr7\Response provides an implementation of Psr\Http\Message\ResponseInterface, an object to be used to aggregate response information for both HTTP clients and server-side applications, including headers and message body content. It includes the following:

class Response
{
    public function __construct(
        $body = 'php://memory',
        $statusCode = 200,
        array $headers = []
    );

    // See psr/http-message's ResponseInterface for other methods
}
Like the Request and ServerRequest, responses are immutable. Any methods that would change state — those prefixed with with and without — all return a new instance with the changes requested.

HtmlResponse and JsonResponse
The most common use case in server-side applications for generating responses is to provide a string to use for the response, typically HTML or data to serialize as JSON. Quantum\Psr7\Response\HtmlResponse and Quantum\Psr7\Response\JsonResponse exist to facilitate these use cases:

$htmlResponse = new HtmlResponse($html);

$jsonResponse = new JsonResponse($data);
In the first example, you will receive a response with a stream containing the HTML; additionally, the Content-Type header will be set to text/html. In the second case, the stream will contain a stream containing the JSON-serialized $data, and have a Content-Type header set to application/json.

Both objects allow passing the HTTP status, as well as any headers you want to specify, including the Content-Type header:

$htmlResponse = new HtmlResponse($html, 404, [
    'Content-Type' => [ 'application/xhtml+xml' ],
]);

$jsonResponse = new JsonResponse($data, 422, [
    'Content-Type' => [ 'application/problem+json' ],
]);
ServerRequestFactory
This static class can be used to marshal a ServerRequest instance from the PHP environment. The primary entry point is Quantum\Psr7\ServerRequestFactory::fromGlobals(array $server, array $query, array $body, array $cookies, array $files). This method will create a new ServerRequest instance with the data provided. Examples of usage are:

// Returns new ServerRequest instance, using values from superglobals:
$request = ServerRequestFactory::fromGlobals();

// or

// Returns new ServerRequest instance, using values provided (in this
// case, equivalent to the previous!)
$request = RequestFactory::fromGlobals(
    $_SERVER,
    $_GET,
    $_POST,
    $_COOKIE,
    $_FILES
);
ServerRequestFactory Helper Functions
In order to create the various artifacts required by a ServerRequest instance, Quantum\Psr7 also provides a number of functions under the Quantum\Psr7\Psr7FunctionsClass for introspecting the SAPI $_SERVER parameters, headers, $_FILES, and even the Cookie header. These include:

Quantum\Psr7\Psr7Functions::normalizeServer(array $server, callable $apacheRequestHeaderCallback = null) : array (its main purpose is to aggregate the Authorization header in the SAPI params when under Apache)
Quantum\Psr7\Psr7Functions::marshalProtocolVersionFromSapi(array $server) : string
Quantum\Psr7\Psr7Functions::marshalMethodFromSapi(array $server) : string
Quantum\Psr7\Psr7Functions::marshalUriFromSapi(array $server, array $headers) : Uri
Quantum\Psr7\Psr7Functions::marshalHeadersFromSapi(array $server) : array
Quantum\Psr7\Psr7Functions::parseCookieHeader(string $header) : array
Quantum\Psr7\Psr7Functions::createUploadedFile(array $spec) : UploadedFile (creates the instance from a normal $_FILES entry)
Quantum\Psr7\Psr7Functions::normalizeUploadedFiles(array $files) : UploadedFileInterface[] (traverses a potentially nested array of uploaded file instances and/or $_FILES entries, including those aggregated under mod_php, php-fpm, and php-cgi in order to create a flat array of UploadedFileInterface instances to use in a request)
URI
Quantum\Psr7\Uri is an implementation of Psr\Http\Message\UriInterface, and models and validates URIs. It implements __toString(), allowing it to be represented as a string and echo()'d directly. The following methods are pertinent:

class Uri
{
    public function __construct($uri = '');

    // See psr/http-message's UriInterface for other methods.
}
Like the various message objects, URIs are immutable. Any methods that would change state — those prefixed with with and without — all return a new instance with the changes requested.

Stream
Quantum\Psr7\Stream is an implementation of Psr\Http\Message\StreamInterface, and provides a number of facilities around manipulating the composed PHP stream resource. The constructor accepts a stream, which may be either:

a stream identifier; e.g., php://input, a filename, etc.
a PHP stream resource
If a stream identifier is provided, an optional second parameter may be provided, the file mode by which to fopen the stream.

ServerRequest objects by default use a php://input stream set to read-only; Response objects by default use a php://memory with a mode of wb+, allowing binary read/write access.

In most cases, you will not interact with the Stream object directly.

UploadedFile
Quantum\Psr7\UploadedFile is an implementation of Psr\Http\Message\UploadedFileInterface, and provides abstraction around a single uploaded file, including behavior for interacting with it as a stream or moving it to a filesystem location.

In most cases, you will only use the methods defined in the UploadedFileInterface.

Cookies
You can easily add and remove cookies to responses.

Add a cookie:
Controller Route Method:

return response(["hola" => 1])->withCookie('var', 'true');

$response = $response->withCookie($var, $foo);
Method Options:

public function withCookie(string $name,
                           string $value,
                           int $expiresAt = 0,
                           string $path = '',
                           string $domain = '',
                           bool $secure = false,
                           bool $httpOnly = false,
                           string $sameSite = '') : Response
Remove a cookie: (Set a cookie with an expired date, to remove a cookie)
$response = $response->withExpiredCookie($key);
Method Options:

public function withExpiredCookie(string $name,
                              string $path = '',
                              string $domain = '',
                              bool $secure = false,
                              bool $httpOnly = false,
                              string $sameSite = '')
Adding and removing a cookie returns a new Response following the immutability clause of Responses.

Advanced Cookie Control
Quantum provides fine grained control of cookies through the Quantum\Psr7\ResponseCookie Class

// Create a cookie with custom values.
$cookie = new ResponseCookie('name', 'value', time() + 3600, '/path', 'domain.tld', $secure, $httpOnly, $sameSite);

// Create a cookie to delete a cookie.
$cookie = ResponseCookie::thatDeletesCookie('name');

// Create a cookie that stays forever (5 years)
$cookie = ResponseCookie::thatStaysForever('name', 'value');

// Create a cookie that expires at a given time.
$now = new DateTimeImmutable();
$tomorrow = $now->modify('tomorrow');
$cookie = ResponseCookie::thatExpires('name', 'value', $tomorrow);

// Add the cookie to a response
$responseWithCookie = $cookie->addToResponse($response);
Encrypted Cookies
Quantum utilizes the SystemEncryptor class to encrypt/decrypt cookies

Encrypting a cookie:

return response()->withEncryptedCookie($key, $value);
Reading an encrypted cookie:

You can read an encrypted cookie from Quantum\Request or from the Quantum\Cookies instance:

From  a Controller injected $request property:
dd($this->request->getEncryptedCookieParam($key));

or from the Cookies instance:
dd(\QM::cookies()->getDecrypted($key));
Psr7 Module Class Map
Namespaces

Exception
Request
Response
Traits

MessageTrait	Trait implementing the various methods defined in MessageInterface.
RequestTrait	Trait with common request behaviors.
Classes

AbstractSerializer	Provides base functionality for request and response de/serialization strategies, including functionality for retrieving a line at a time from the message, splitting headers from the body, and serializing headers.
HeaderSecurity	Provide security tools around HTTP headers to prevent common injection vectors.
PhpInputStream	Caching version of php://input
Request	HTTP Request encapsulation
RequestFactory	 
Response	HTTP response encapsulation.
ServerRequest	Server-side HTTP request
ServerRequestFactory	Class for marshaling a request object from the current PHP environment.
StreamFactory	 
UploadedFileFactory	 
UriFactory
 

 


The Application Level
ServerRequestMessage (PSR7 Implementation)
For server-side applications, Quantum\Psr7\ServerRequest implements Psr\Http\Message\ServerRequestInterface, which provides access to the elements of an HTTP request, as well as uniform access to the various elements of incoming data. The methods included are:

class ServerRequest
{
    public function __construct(
        array $serverParams = [],
        array $fileParams = [],
        $uri = null,
        $method = null,
        $body = 'php://input',
        array $headers = []
    );

    // See psr/http-message's ServerRequestInterface for other methods.
}
The ServerRequest is immutable. Any methods that would change state — those prefixed with with and without — all return a new instance with the changes requested. Server parameters are considered completely immutable, however, as they cannot be recalculated, and, rather, is a source for other values.

You can also request a PSR7 response from Quantum\Request like:

$request = QM::request()->toPsr7();

or from a Controller:
$request = $this->request->toPsr7();
The Application Level
Full Page Cache
Quantum provides a powerful full page mechanism.

It is enabled through the PageCacheMiddleware.

Once the middleware has been enabled you can configure the cache globally per app, and fine tune it per route.

Enabling the Middleware:
In your App::init method execute the middleware at the last position.

Insert PageCacheMiddleware::class in your middleware declaration list.

public function init()
{
    $this->runMiddlewares([ValidateAppAccess::class, ValidateAppRoutes::class, ValidateAppRoutesRateLimit::class, ValidateRouteAccessLevel::class, PageCacheMiddleware::class]);
}
Configuring the Cache:
Full Page Cache must first be enabled in your hosted apps configuration (/local/config/apps.php)

'full_page_cache' => 1, //Enable or disable the cache for this app
'full_page_cache_all_routes' => 0, //Enable cache automatically across all registered routes
'full_page_cache_expiration' =>, 300 //FPC Expiration time in seconds
'full_page_cache_logged_in_users' => 0, //Cache pages for every individual logged in user
'full_page_cache_rule' => 'cache_everything' //Set to cache_everything or ignore_query_string
'full_page_cache_optimize_html' => 1 //Optimize the generated html before caching it
Route Cache Control:
You can fine tune the full page cache on a per route basis in its config declaration: (routes.php)

'page_cache' => 1, //Enable or disable the cache in this route
'page_cache_expiration' =>, 300 //FPC Expiration time in seconds
'page_cache_logged_in_users' => 0, //Cache this page for each individual logged in user
'page_cache_rule' => 'cache_everything' //Set to cache_everything or ignore_query_string
'page_cache_optimize_html' => 1 //Optimize the generated html before caching it
 

 

 

 

 

Authorization
Authorization
Login, Logout, Authentication
Quantum includes a mechanism for managing users and their access to every Route in the system.

In order to properly function the Default database has to be imported and a domain has to be pointed to the auth application included.

The auth application is included in the quantum framework, this application acts as a central access point to the other applications in the quantum framework.

In order to create an authorization workflow:

Create a standard quantum app.
./teleport app name=MyApp
Create a Controller that inherits from AuthClientController:

class AuthController extends AuthClientController
{

    function __construct()
    {
        parent::__construct();
    }

}
Create the following routes:

array(

    'uri' => '/auth/login',
    'controller' => 'auth',
    'method' => 'login',
    'min_access_level' => 'public',
    'rate_limit' => '1000',
    'rate_limit_time' => '3600',
    'csrf_check_enabled' => '1',
    'http_request_methods' => 'GET'
),

array(

    'uri' => '/auth/logout',
    'controller' => 'auth',
    'method' => 'logout',
    'min_access_level' => 'public',
    'rate_limit' => '1000',
    'rate_limit_time' => '3600',
    'csrf_check_enabled' => '1',
    'http_request_methods' => 'GET|POST'
),

array(

    'uri' => '/logout',
    'controller' => 'auth',
    'method' => 'logout',
    'min_access_level' => 'public',
    'rate_limit' => '1000',
    'rate_limit_time' => '3600',
    'csrf_check_enabled' => '1',
    'http_request_methods' => 'GET'
),
Add a new auth_client to the auth_clients table:

EXAMPLE:
id	uri	name	client_id	client_secret	encryption_key	public_key	private_key	dev_auth_redirect_url	production_auth_redirect_url
2	clubhub	Club Hub Admin	6be9d571442b77023838162e	NULL	NULL	NULL	NULL	http://clubhub.localhost/	https://clubhub.host/
You can leave empty the client_secret, encryption_key, public_key, and private_key they will be generated automatically.

After this you should be able to access the auth login endpoint:

some.app.com/auth/login

This will do the proper request to the auth app which after authorization of the user will redirect back to the app.

An example of this implementation can be found in the admin and timeclock apps contained in the current Quantum project.

Authorization
Route Access
Every Route in the Quantum framework contains the previsions for specifying the required access level.

array(

    'uri' => '/',
    'controller' => 'index',
    'method' => 'index',
    'strict_access_levels' => 'registered,superadmin,admin',
    'session_rate_limit' => '5600',
    'session_rate_limit_time' => '3600',
    'rate_limit' => '3000',
    'rate_limit_time' => '3600',
    'csrf_check_enabled' => '1',
    'http_request_methods' => 'GET',
    //'allowed_countries' => array ("CN", "localhost"),
    //'allowed_ips' => array('::1', '50.193.88.145'),
    //'blocked_ips' => array('::1', '50.193.88.145'),
    //'min_access_level' => 'registered',
    //'max_access_level' => 'public',
),
In this example, we can notice the strict_access_levels, the min_access_level and the max_access_level Route properties.

strict_access_levels: This property takes a comma-separated list of access levels, the user has to belong specifically to this access level for access to be granted.
min_access_level: You can define a minimum access level, every level with a weight above it will be grant access, if a maximum access level is defined it will define the maximum access level weight to be applied.
max_access_level: The maximum access level to be granted access.
 

The Teleport CLI
The Teleport CLI
The Teleport Command Line Interface
Quantum includes a handy tool for generating controllers, models, views and for running other system tasks.

Teleport is located inside the quantum/script folder.

teleport.png

Basic access:
cd quantum/script
Creating an app:
./teleport app name=myapp
Creating a controller:
./teleport controller app=myapp name=blog
Creating a model:
./teleport model app=admin name=user 
You can also generate empty function stubs inside the model by defining a comma-separated list in the parameters public, private and protected:

./teleport model app=admin name=user public=index private=some,functions private=more,stuff
Create a template
./teleport template name=cms app=admin
Create a view
./teleport view app=admin controller=blog action=index template=cms
Start/Stop Maintenance
./teleport start-maintenance
./teleport stop-maintenance
Teleport Master Keys
./teleport master-keys
Teleport GeoIpDB Update
./teleport geoipdbupdate
Teleport Documentation
Doxygen
./teleport doxygen-api-docs
./teleport doxygen-apps-docs
./teleport doxygen-global-docs

PhpDoc
./teleport phpdoc-api-docs
./teleport phpdoc-apps-docs
./teleport phpdoc-global-docs
Teleport a Test
./teleport test name=something
 

Tests
Tests
Creating tests
Quantum includes the phpunit test framework

To create a test you use Teleport.

./teleport test name=Something

This will create a file called SomethingTest inside the folder:

/quantum_dev/tests/SomeTestTest.php

The Test will look like:

<?php

require_once(__DIR__."/../composer/vendor/autoload.php");
require_once (__DIR__."/../quantum/kernel/quantum.php");


use PHPUnit\Framework\TestCase;


class SomeTestTest extends TestCase
{
    public function testSomething()
    {
        $req = new \Quantum\CurlRequest("https://google.com");

        $this->assertInstanceOf(\Quantum\CurlRequest::class, $req);

}


}
Every function inside a Test Class will be called automatically, for more documentation check the phpunit docs.

Running Tests
To run tests, you must run :

./test.sh
or 

./testverbose.sh

This will run all tests found inside the tests directory.

Example output:

Carloss-MacBook-Pro-3:tests carlosbarbosachinas$ ./test.sh
PHPUnit 5.7.27 by Sebastian Bergmann and contributors.

AutoGetterSetter
 [x] Create
 [x] Can get and set property through magic method
 [x] Child can get and set property

CurlRequest
 [x] Create
 [x] Cannot create empty
 [x] Can execute

Kernel
 [x] Can create

Multiton
 [x] Uniqueness
 [x] Uniqueness for every instance
 [x] Created value tree works

Observer
 [ ] Register and dispatch

SomeTest
 [x] Something

ValueTree
 [x] Can be created from array
 [x] Can be created empty
 [x] Cannot be created from string
 [x] Can set and get
 [x] Can get from passed array to constructor
 [x] Can get property through magic method
 [x] Can get and set property through magic method
 [x] Check existence of property
 [x] Array access get and set
 [x] Exception triggered if auto call fails
 [x] Exception triggered if valuetree is inmutable
 [x] Locked estate
 [x] Fallback property is returned
 [x] Iterator
You can find plenty of example inside the test directory

Shared Services