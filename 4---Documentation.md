Reactive Reports can be used from Scala and Java. Here is an outline of the methods in Scala and Java, their method signature and examples. 

### Table of Contents

 - [Scala API](#scala-api)
    - [`Report` class](#report-class)
      - [Class public variables](#class-public-variables)
      - [Constructor](#report)
      - [setExternalFont](#2---setexternalfont)

## Scala API
Listed below are the Scala methods that can be used to generate PDF reports. 

## Report Class
### Class Public Variables
 - `font` - Default report font. 
     - **Default value:** `RFont(10, "Helvetica")`
     - **Example:**
     ```
     val myFont = RFont(12, "Helvetica")
     report.font = myFont
     ```

### 1 - Constructor
`Report(name: String, orientation: ReportPageOrientation.Value = ReportPageOrientation.PORTRAIT, pageFormat: ReportPageFormat = LetterFormat,persistence: PersistenceFactory = null, pdfCompression: Boolean = true)(implicit pdfFactory: PdfFactory)`

**Parameters:**

 - `name: String` - Name of the output PDF file

 - `orientation: ReportPageOrientation` - can be `ReportPageOrientation.PORTRAIT` or `ReportPageOrientation.LANDSCAPE`. Default is `ReportPageOrientation.PORTRAIT`.

 - `pageFormat: ReportPageFormat`  - Format, or size, of the page. The default is `LetterFormat`. Other formats are `CustomFormat`, `A3Format`, `A4Format`, `A5Format`

 - `persistence: PersistenceFactory` - Memory manager plugin. This is a plugin that is used for memory pagination. The default value is `null`, and for this, it uses RocksDB plugin. Other examples are Derby plugin, Hash Table in memory

 - `pdfCompression: Boolean` - When it writes the PDF, the PDF blocks are compressed. It means the PDF has a small size. By default, it's `True`. It can be set to `False` to debug the PDF.  

 - `implicit pdfFactory: PdfFactory` - An implicit parameter, which can be taken from context. This parameter needs to be defined as `implicit` before this function call. The only value, currently, is `PdfNativeFactory`
    
    E.g.: `implicit val pdfFactory: PdfFactory = new PdfNativeFactory()`

**Example:**
 ```
 implicit val pdfFactory: PdfFactory = new PdfNativeFactory()
 val report = Report("DailyTradingBlotter.pdf", ReportPageOrientation.LANDSCAPE)
 ```

### 2 - setExternalFont
`def setExternalFont(externalFont: RFontFamily): Unit`

**Parameters:**
 - `externalFont: RFontFamily` - Variable that defines an external font family, and which will be attached to the report 

**Example:**
```
val path = "examples/src/main/scala/com/sysalto/report/example/fonts/roboto/"
val fontFamily = RFontFamily(name = "Roboto",
			     regular = path + "Roboto-Regular.ttf",
			     bold = Some(path + "Roboto-Bold.ttf"),
			     italic = Some(path + "Roboto-Italic.ttf"),
			     boldItalic = Some(path + "Roboto-BoldItalic.ttf"))
report.setExternalFont(fontFamily)
```

# Java API

