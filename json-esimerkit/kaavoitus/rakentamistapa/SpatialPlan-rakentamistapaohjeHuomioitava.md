# json-esimerkit/kaavoitus/rakentamistapa/SpatialPlan-rakentamistapaohjeHuomioitava 
Automaattisesti generoitu YAML-tiedostosta json-esimerkit/kaavoitus/rakentamistapa/SpatialPlan-rakentamistapaohjeHuomioitava.yml. Älä muokkaa tätä tiedostoa käsin.
```json
{
  "planKey": "43ec642a-61d7-427d-9aa1-4046ca994b54",
  "lifeCycleStatus": "http://uri.suomi.fi/codelist/rytj/kaavaelinkaari/code/04",
  "planDescription": "Asemakaavahanke pohjautuu kunnan ja maanomistajien aloitteeseen.\n\nKunnan tavoitteena on edistää alueen elinkeinotoimintaa sekä muodostaa alueelle laadukasta ja hyvää ympäristöä.",
  "geographicalArea": {
    "srid": "3880",
    "geometry": {
      "type": "Polygon",
      "coordinates": [
        [
          [
            26478702.60108519718051,
            7029331.334927463904023
          ],
          [
            26478697.929997764527798,
            7029403.881606954149902
          ],
          [
            26478916.056107863783836,
            7029386.633908946067095
          ],
          [
            26478906.826859507709742,
            7029310.251410139724612
          ],
          [
            26478702.60108519718051,
            7029331.334927463904023
          ]
        ]
      ]
    }
  },
  "planAnnexes": [
    {
      "attachmentDocumentKey": "23fc6f75-a251-410a-b433-bba81114a03b",
      "documentIdentifier": "document-456568",
      "name": {
        "fin": "RAKENTAMISTAPAOHJE - Asemakaava ja asemakaavan muutos nro 12234 PaikkaKunta"
      },
      "personalDataContent": "http://uri.suomi.fi/codelist/rytj/henkilotietosisalto/code/1",
      "categoryOfPublicity": "http://uri.suomi.fi/codelist/rytj/julkisuus/code/1",
      "accessibility": true,
      "retentionTime": "http://uri.suomi.fi/codelist/rytj/sailytysaika/code/01",
      "languages": [
        "http://uri.suomi.fi/codelist/rytj/ryhtikielet/code/fi"
      ],
      "fileKey": "a25ca751-c5a2-41a7-b013-959775f5c47d",
      "descriptors": [
        {
          "descriptorIdentifier": "http://www.yso.fi/onto/yso/p15728",
          "descriptor": "julkisivut"
        },
        {
          "descriptorIdentifier": "http://www.yso.fi/onto/koko/p85761",
          "descriptor": "piha-alueet"
        },
        {
          "descriptorIdentifier": "http://www.yso.fi/onto/koko/p8076",
          "descriptor": "pysäköintialueet"
        }
      ],
      "documentDate": "2024-01-01",
      "typeOfAttachment": "http://uri.suomi.fi/codelist/rytj/RY_AsiakirjanLaji_YKAK/code/21"
    }
  ],
  "generalRegulationGroups": [
    {
      "generalRegulationGroupKey": "b4e8033a-20dc-4eea-90f5-b0f7fa3f985d",
      "titleOfPlanRegulation": {
        "fin": "Rakentamistapaohjetta noudatettava"
      },
      "planRegulations": [
        {
          "planRegulationKey": "594299e0-d7ee-4429-889a-4004bcef7450",
          "lifeCycleStatus": "http://uri.suomi.fi/codelist/rytj/kaavaelinkaari/code/04",
          "type": "http://uri.suomi.fi/codelist/rytj/RY_Kaavamaarayslaji/code/sanallinenMaarays",
          "additionalInformations": [
            {
              "type": "http://uri.suomi.fi/codelist/rytj/RY_Kaavamaarayksen_Lisatiedonlaji/code/rakentamistapaohjeHuomioitava"
            }
          ],
          "value": {
            "dataType": "LocalizedText",
            "text": {
              "fin": "Kaava-alueen uudisrakentaminen on suunniteltava kaavan liittenä olevan rakentamistapaohjeen mukaisesti"
            }
          },
          "verbalRegulations": [
            "http://uri.suomi.fi/codelist/rytj/RY_Sanallisen_Kaavamaarayksen_Laji/code/suunnittelumaarays"
          ]
        }
      ]
    }
  ],
  "planObjects": [
    {
      "planObjectKey": "7c093fdb-21e3-4ba7-8a20-aa682ce56666",
      "lifeCycleStatus": "http://uri.suomi.fi/codelist/rytj/kaavaelinkaari/code/04",
      "name": {
        "fin": "Kortteli 1"
      },
      "undergroundStatus": "http://uri.suomi.fi/codelist/rytj/RY_MaanalaisuudenLaji/code/02",
      "geometry": {
        "srid": "3880",
        "geometry": {
          "type": "Polygon",
          "coordinates": [
            [
              [
                26478702.60108519718051,
                7029331.334927463904023
              ],
              [
                26478697.929997764527798,
                7029403.881606954149902
              ],
              [
                26478916.056107863783836,
                7029386.633908946067095
              ],
              [
                26478906.826859507709742,
                7029310.251410139724612
              ],
              [
                26478702.60108519718051,
                7029331.334927463904023
              ]
            ]
          ]
        }
      }
    }
  ],
  "planRegulationGroups": [
    {
      "planRegulationGroupKey": "b4e8033a-20dc-4eea-90f5-b0f7fa3f985d",
      "titleOfPlanRegulation": {
        "fin": "Erillispientalojen alue"
      },
      "letterIdentifier": "A0-1",
      "planRegulations": [
        {
          "planRegulationKey": "fece18b9-74d0-4067-a48e-b30577300e42",
          "lifeCycleStatus": "http://uri.suomi.fi/codelist/rytj/kaavaelinkaari/code/04",
          "type": "http://uri.suomi.fi/codelist/rytj/RY_Kaavamaarayslaji/code/erillistenAsuinpientalojenAlue",
          "additionalInformations": [
            {
              "type": "http://uri.suomi.fi/codelist/rytj/RY_Kaavamaarayksen_Lisatiedonlaji/code/paakayttotarkoitus"
            }
          ]
        }
      ]
    }
  ],
  "planRegulationGroupRelations": [
    {
      "planObjectKey": "7c093fdb-21e3-4ba7-8a20-aa682ce56666",
      "planRegulationGroupKey": "b4e8033a-20dc-4eea-90f5-b0f7fa3f985d"
    }
  ]
}
```
