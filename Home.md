Welcome to the TreeView wiki!
library(xml2)

xmlData <- read_xml("D:/TME/UC #15/ACTUAL_EXPORT_RESULT_SOUTH.xml")

children <- xml_children(xmlData)
  #"EXCCU" %in% children

class(children)
  
firstLevel <- children[grepl('class="BSC"', children)]

firstLevel

firstLevel_chr <- as.character(firstLevel)

library(stringr)

str_locate_all('distName="PLMN-PLMN', firstLevel_chr)

locate_firstBit <- gregexpr('distName="PLMN-PLMN', firstLevel_chr)

for(i in 1 : length(locate_firstBit)){
  firstBits[i] <- locate_firstBit[[i]][1]
}

locate_secondBit <- gregexpr('"', firstLevel_chr[firstBits[i]:])

for(i in 1 : length(locate_secondBit)){
  secondBits[i] <- locate_secondBit[[i]][1]
}



firstLevelElements <- "PLMN" %in% firstLevel[1]

secondLevel <- children[]