[ELAN](https://en.wikipedia.org/wiki/ELAN_software) is a video annotation tool with a variety of linguistic features. ELAN offers multi-tier annotation, which allows transcription, morpheme-glossing, translation, etc. and has support for multiple speakers. Files produced by ELAN have `.eaf` extensions and are essentially XML files. They can be parsed with DOM, SimpleXML, and other XML parsers.

## Navigating the XML file with XPath
The concordance feature of our website will require searching through XML files. To do so, it is important to select the correct tiers using [SimpleXML's XPath](http://php.net/manual/en/simplexmlelement.xpath.php). To begin, we'll write some PHP code that loads an XML file of choice:
~~~~
$xml = simplexml_load_file('elan_files/Intro.eaf');
~~~~
This code opens the ELAN file titled `Intro.eaf` and stores it in the `$xml` variable. To make sure the file loaded correctly, we can add the following code:
~~~~
if ($xml != null) {
    echo "The file loaded!";
}
else {
    echo "The file didn't load.";
}
~~~~
Once the file is loaded correctly, we can find specific attributes and values using XPath. For example, let's print the date of the file. Here's where it's located in the ELAN file `Intro.eaf`:
~~~~
<?xml version="1.0" encoding="UTF-8"?>
<ANNOTATION_DOCUMENT AUTHOR="" DATE="2017-05-26T15:17:14-05:00" FORMAT="3.0" VERSION="3.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.mpi.nl/tools/elan/EAFv3.0.xsd">
~~~~
Here, `ANNOTATION_DOCUMENT` is an element with attribute `DATE`. We access attributes using the `@` symbol. To print the date, write the following code:
~~~~
echo "Date: " . ($xml->xpath("/ANNOTATION_DOCUMENT/@DATE"))[0];
~~~~
### Indexing and XPath
Note that XPath returns an array, so we use the `[0]` to retrieve the value from this array. If multiple paths existed, we could choose some other index to retrieve a different value. For example, the ELAN file includes several time-slots for each glossed section, as shown in the below code:
~~~~
<?xml version="1.0" encoding="UTF-8"?>
<ANNOTATION_DOCUMENT AUTHOR="" DATE="2017-05-26T15:17:14-05:00" FORMAT="3.0" VERSION="3.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.mpi.nl/tools/elan/EAFv3.0.xsd">
    <HEADER MEDIA_FILE="" TIME_UNITS="milliseconds">
        <MEDIA_DESCRIPTOR MEDIA_URL="file:///Users/Nicholas/Desktop/ELAN/___Intro-Ingi Cansecho Ande.mp4" MIME_TYPE="video/mp4"/>
        <MEDIA_DESCRIPTOR MEDIA_URL="file:///Users/Nicholas/Desktop/ELAN/___Intro-Ingi Cansecho Ande_wav.wav" MIME_TYPE="audio/x-wav"/>
        <PROPERTY NAME="URN">urn:nl-mpi-tools-elan-eaf:97b8ab3b-d2a5-428a-aa68-0aa304ba1c44</PROPERTY>
        <PROPERTY NAME="lastUsedAnnotationId">464</PROPERTY>
    </HEADER>
    <TIME_ORDER>
        <TIME_SLOT TIME_SLOT_ID="ts1" TIME_VALUE="43536"/>
        <TIME_SLOT TIME_SLOT_ID="ts2" TIME_VALUE="45004"/>
        <TIME_SLOT TIME_SLOT_ID="ts3" TIME_VALUE="45265"/>
        <TIME_SLOT TIME_SLOT_ID="ts4" TIME_VALUE="47146"/>
        <TIME_SLOT TIME_SLOT_ID="ts5" TIME_VALUE="47746"/>
~~~~
Therefore, the array returned by XPath might include several different values for the following path:
~~~~
echo ($xml->xpath("/ANNOTATION_DOCUMENT/TIME_ORDER/TIME_SLOT/@TIME_VALUE"))[1];
echo ($xml->xpath("/ANNOTATION_DOCUMENT/TIME_ORDER/TIME_SLOT/@TIME_VALUE"))[4];
~~~~
Where the different index choices would return `45004` and `47746` respectively.
### Using attributes with XPath
When multiple elements of the same type exist, another option is to only select ones with a certain attribute. Therefore, we can specifically look for the element with, for example, `TIME_SLOT_ID="ts4"`. This is done below:
~~~~
echo ($xml->xpath("/ANNOTATION_DOCUMENT/TIME_ORDER/TIME_SLOT[@TIME_SLOT_ID='ts4']/@TIME_VALUE"))[0];
~~~~
As expected, this outputs `47146`. More information can be found on [this Stack Exchange post](https://stackoverflow.com/questions/4835891/extract-value-of-attribute-node-via-xpath).

## Searching the XML file
This section is relevant to work on the concordance. Given a word in A'ingae, we can return all instances of it and the corresponding English sentences. Beware, this section _currently_ requires that tiers are named as **Transcription** and **Gloss** separately. This is case sensitive and should be fixed in a later update.

To begin, load the file as above and select some word to search for in the ELAN file.
~~~~
$xml = simplexml_load_file('elan_files/Intro.eaf');
$find_me = "canse'fa";
~~~~
Although this should eventually be extended to a multi-file search, it is for now limited to a single ELAN file with glossing tiers described above. Now that we have a word to search for, we will iterate over all A'ingae sentences and look for instances of that word:
~~~~
$sentence_list = ($xml->xpath("/ANNOTATION_DOCUMENT/TIER[@LINGUISTIC_TYPE_REF='Transcription']/ANNOTATION/ALIGNABLE_ANNOTATION"));
foreach ($sentence_list as $transcription) {
    $id = $transcription[ANNOTATION_ID];
    $sentence = $transcription->ANNOTATION_VALUE;
}
~~~~
### Finding sentences containing "________"
Note that we also gather the `ANNOTATION_ID` so that we may find the corresponding `ANNOTATION_REF`, i.e., the ID of the corresponding English gloss for this sentence. Now, we can search for the given word and print the sentence if it contains the word we want:
~~~~
$sentence_list = ($xml->xpath("/ANNOTATION_DOCUMENT/TIER[@LINGUISTIC_TYPE_REF='Transcription']/ANNOTATION/ALIGNABLE_ANNOTATION"));
foreach ($sentence_list as $transcription) {
    $id = $transcription[ANNOTATION_ID];
    $sentence = $transcription->ANNOTATION_VALUE;
    $words = explode(" ", $sentence);
    foreach ($words as $word) {
        if (strtolower($find_me) == strtolower($word)) {
            echo $sentence;
            echo "<br/>";
        }
    }
}
~~~~
### Finding a matching English gloss
Finally, we can use the `$id` variable to find the corresponding gloss for the sentence in question. Simply use the XML XPath as discussed above to find the gloss with the corresponding `ANNOTATION_REF` attribute:
~~~~
$sentence_list = ($xml->xpath("/ANNOTATION_DOCUMENT/TIER[@LINGUISTIC_TYPE_REF='Transcription']/ANNOTATION/ALIGNABLE_ANNOTATION"));
foreach ($sentence_list as $transcription) {
    $id = $transcription[ANNOTATION_ID];
    $sentence = $transcription->ANNOTATION_VALUE;
    $words = explode(" ", $sentence);
    foreach ($words as $word) {
        if (strtolower($find_me) == strtolower($word)) {
            echo $sentence;
            echo "<br/>";
            $gloss = ($xml->xpath("/ANNOTATION_DOCUMENT/TIER[@LINGUISTIC_TYPE_REF='Gloss']/ANNOTATION/REF_ANNOTATION[@ANNOTATION_REF='$id']/ANNOTATION_VALUE"))[0];
            if ($gloss != null) {
                echo $gloss;
                echo "<br/><br/>";
            }
        }
    }
}
~~~~
## Searching multiple XML files
Searching multiple XML files is not very difficult. Simply locate the files, store the filenames in an array, and iterate through them, performing the above steps to search for any given word. In the below code, all XML files are stored in the `elan_files` directory:
~~~~
$files = scandir('elan_files');
foreach ($files as $file) {
    if (substr($file, -4) == ".eaf") {
        echo "Good file!<br/>";
        $xml = simplexml_load_file('elan_files/' . $file);
    }
}
~~~~
Note that we check if each file is of type `.eaf` to avoid searching the automatically generated `.pfsx` preferences file generated by ELAN.