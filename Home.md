Welcome to the hackaton-lsp-nuts wiki!

Sequentiediagrammen
[API-specificaties Nuts-ode: ](https://nuts-node.readthedocs.io/en/stable/pages/integrating/api.html)

# 1.1 Onboarding
[Onboarding sequentiediagram](https://www.planttext.com/?text=xLXjJ-D64FwUNp7Yf0gaciBrUbKHe3DtrGcr0XJk-90lrTeUx2NshhjU1v9VtzdrszfEmijLQf7k0oBUpDlEFFFCn1yApPGkitJ2IYr5cGMeu73_OFzWSYOVuABKnLy5YeXEtqZ5H8mAemb0Jbeyv3aJ6dQkAu7hPQ4nsm5MG7KoaAiEBsI44_e4WNoOq1_i-9VJBxvdNC4VCiyn5IIo0sy-AqGni3754FcYjZ88OtfcuuLpOMDGHJYGO5761SlpnZrK_czcDpDozoUF4_rPiUKQkpFVuxNLW0kGojptxS5GSdOv_UpvPrPmnO9Qxl2tePmVAImAL5p4b1L5zx4gB8gAMkVT-pLHt8YFLcuXmbhibr48FfLHyO9fZhLf2hwoNkgeLdj_q5R0AK6RNDYTIHKp9WAE9BxN9ESiBN7I3meBMQgmTRNxS7wzL-NfuR1szglZB5QopE7wzozVh-0dk1I1P2gYB4mc9oTGeAOl5oGiLG4d9wsuFR-nv-31cP8YaMM5BmUrdB8Iq56DHk_K0TmHX0gPHlXq_ibeXPelp6EBKt24DwZESPap_aHXyWEH3CiCXHvfj2f7SEmAdf9aXEFW7DrZqdLxW8mTGR6agvCXp_6uCH4AOqvzge3ESia5DSmF4CeoosKf8WBbWbCzWtZb5Ot_TUaIafwLGOLzXDOS2Eh1K6OP3B_eR7gt2LUZxoKLCsbEoSBcWAoI3U6HQfHvz3-e1YcinR8X7W9qOs4zd1lIWe6lJP1kISxSin_S1WCki9-aC4hd80UdRH3RK-g4shDmtAlYDeXlJiwtmBoNmXS2NTNHUAJFRvVF1xlgK360-_OQROByVruZxxJpU2uK3nED0hhXxrqf-R04bXRWNtip7zo-qQeiD51O2KYT8Cq7mc94FhYHbw8U6v3Y0jEDt5TPYNW4Dwl5oemfNXGboSbRU_9LiO-TsSce-BIOy1WMaXoPorBuOotG9OrsOMJHc71AjuKvwkpP0EsujDTsncA2BDL9o1I2cSt2ZdWfndEoDxgzYcay0bZ0ly_ERvsTMk8SXQ3g3ZhsgKConPYOARNRMOsJ06a5PwJo-EGZB5dmhjmIlxvnE6BkZXVeLXcZ50CzyQXfm1HlgpZjQIT4cxX_DUtts7gxYp9DIK6p0Ec3laDBtfv9PjNDLNwFBIzQroFV8JKR_bsQBgTCMYr6jY0jSYz2-j626T6I5TsDgBpttBeikRudaa7pEKDT-stbzo2JT8g6C9g8xitUBCmrOymOcrV-Euy34u-wx4VeU6HIQUPLILtdT4DQ-xnb6HJoCaXvEAP3QXaBDoBOUiwEjw6jZFLzENfLoz5B2QxPTfv8SQzd1Nen9RKPSKZfaR8-kHMTtN9GmGjEt61OnjG1mRSCqP4743NGjYJdLIr9ug9FHfPSIDVezxtF5R-BxViSfv9Ryaar6LtXb3rh9wGTija7DoUjsmdhcT_R2itrVDhKfU8hkt0zSpziz5V_xeQuRKTfxzCYw3atUaO4pfhQoyCKYpAbbjVE2vuZ4_3XVXEpoOnnGV-JqdGyYaAJ6-e8KyS4Ww064I7sHwFxrjKLbMx3NIj-PvQ1bVr9aVAxkTNukTKWmvhYlEzU7zfV6QPaTLuMh5tbmruwtkrtEfsP1YbMnBMnDRbjdJ_G9_FAzHy0)

## 1.1.1 Setup Vendor bgz-receiver
1.1.1.1 Registreer endpoints

POST /internal/didman/v1/did/{{did-vendor}}/endpoint
`body 1:`
`{`
  `"type": "fhir",`
  `"endpoint": "{{proxy-address}}/fhir"`
`}`

`body 2:`
`{`
  `"type": "oauth",`
  `"endpoint": "{{proxy-address}}/oauth"`
`}`

`body 3:`
`{`
  `"type": "notification",`
  `"endpoint": "{{proxy-address}}/notification"`
`}`

1.1.1.2 Registreer compoundService bgz-receiver
POST /internal/didman/v1/did/{{vendorDid}}/compoundservice

`body:`
`{`
  `"type": "bgz-receiver",`
  `"serviceEndpoint": {`
    `"oauth": "{{vendorDid}}/serviceEndpoint?type=oauth",`
    `"notification": "{{vendorDid}}/serviceEndpoint?type=notification"`
  `}`
`}`

1.1.1.3 Registreer compoundService bgz-sender
POST /internal/didman/v1/did/{{did-vendor}}/compoundservice

`body:`
`{`
  `"type": "bgz-sender",`
  `"serviceEndpoint": {`
    `"oauth": {{vendorDid}}/serviceEndpoint?type=oauth,`
    `"fhir": {{vendorDid}}/serviceEndpoint?type=fhir`
  `}`
`}`

1.1.3 Aanmaken VzvzUraCredential 
Aanmaken van een VzvzUraCredential met de volgende inhoud:

`{`
  `“type”:[“VerifiableCredential”,”VzvzUraCredential”],`
  `“issuer”: ”<did:vzvz>”,`
  `“credentialSubject”: {`
    `“id”: ”<did:lspCareProvider>”,`
    `“ura”: ”urn:oid:2.16.528.1.1007.3.3.<URA>”`
  `}`
`}`

via standaard api: /internal/vcr/v2/issuer/vc

1.2 Notificatie van sender-nuts naar receiver-aorta

[Notificatie van sender-nuts naar receiver-aorta sequentiediagram](https://www.planttext.com/?text=rLTRRnev57wVNt54fIqe32HLBrf4s98sxRAjGWHfLagxgioC6Lp0dhKz1AXsV_kUOy-GuLQrVTi84SPphj-v-gMnJDjiFWjOPfNCvYEkuQnn5WHMs1c7IXUFjJ1SSmduaSgAiOZeiH84PYfaoZIRmuLQNhCu5ZA1PwV1I2sXSfLP0qCkOvHOlLCwOKoE1CV7MWKUzJMJ2H_mE0104LP48cNIGYNd6AwCvVCAi4B63fq_l58n3_0NeCR0g-ts1pVTq2b_fzAKpoJIeCAtcdEvg-nQg-KgTv5PmOTSBxXsMg-xmntg0O-uMEHATmGDBi2fx4d7h4sqOzRjtUqTMl5U91FxLhFL0G5ttL3ax2CXGMd2uSdfBkLTV_0sx5uumZKRvNHdl-xITMFD3GQEObBo2wDaSfwdpmzOSIjVERg5Z7AoPticb13BHQFnNdfcuvpj-UcXo6nGF90J3foBMSQ3RQEuKPcEDgggozwmvd5QdkNANfIKdPz3byavcsA-Kb3GsWcQkqPpbNobKPkqWitGHQKqMCKJJ4NyR-7Dxxr1g7Dr1ixFWo3HAakXmieoGFD46AlTGmN1oNCsx9JIiWM6CnrDu7NlDQZnWzzzdK1LiZclGoJigeRyM5KSD7cF3m1hnQUUBQNFY1c1nZAiFeQbXbujkB4YmS2QTCQODOvhQ9cC6TCnTAzxBMWAQRcMRDPSHBgvUD8KncGSVqLDRvXZUZNXqPJCYzHy98ugW4mAj4cG9iAP3DxuJTv2k76-1UtsZi-Tpb6G1WvAF1ybQzX5ESBWmYTPDPuLfTRfrEFedaP6rk4wqwaol3_-OB1ZNIHteMUe7C3skr7wBa_xqvrtdQqkWJcmmZBQSilisnGB2oDkDHzRc71Bz4LvXJa8ZkuUxPvp3gY8ZIMV8mYKXLC3KqmEgYL8izdCjJd8LUCZnlEUIScHtEhCM0mZO6YnCqGJ2zKr5h6I8uMOu6cjx3V-SELqo_LKYoy9i0Zhmc2jK6svyia7Wci5fVb0PHetver5mnyvWl26cMcjN5RktOfAg3H-1DbzD67U2BIE17d1Ax8sLHX6L2ZYJNhyIEYHRyvaSt56lvfVyUkVe4aLaQfCnjX25-XHysjnCFG7DwkK8rsXlWbVYv_-3O2Jr8AoML35zfBDB5K7Zbcoyg3S5bIm8CA2ZH3Q5j_AmNFG-ovq95tBTNcPYt05-OsQ_3l31f17-yO5k-hcFBSaPn51sOkdFu8rrG8XhRsEqEi8NKPj-y0YAnRCyeVvl-iNZkZM8LlRxI_tDanmm_2EWYyVdtC95jY7GHT-0PQc61bqeK3PKG69FL38lfdVhXVh3vezJ15eKtYfEM-QNIvc1n7w6rFkPfh1vkIdclOMJFHNDjNr9q86sll6OW21rE5wGHYGsNh7xDnxMXDQ1DP0PHRxGa-E5LHtcUhW3APGAHcA61klhHttVs9jQbhDPfgDPY9gBD2-XgJwep6pQdwukBouVN_vlbbQNKxyq3_faPunmo2VX2UdZHUDvQCIbITwe744OSdqpQl30BgbQ0DSTTkfEcLAxxNpZRws40WAQIwx7fBjsnbd7bBwf_FDo_YVPLlPw0Ee5Sc7MsGBV35VBgC9NHKsNQdAibXm6V7pjejBfmuc6ttXaVtikaWTFcBebCwV_i85uYCkR9j74waKUVSJj_FfttQay7Xf8tID7bE_MQXnPdZ79xO3UeQZEaU3ncUYL8ANfLX54Em1vbRY3KnxJfaKTmAENha6vgtyx5RbEbf-qDWEMVjTnkPubfjxkysKjgpSC7NU9OzDZJq6Hn_p_GwzDLBm4jI2Ap-aGuWq9r8tkQlqtS2xOqQB3ue03ArUVSPjXdREJxYtzt7-8Yuo3seDiJXa-FxaAIqaRjyWEMEbvu1tZwlhxH637pHoOolkKj8usl9etLTXxbbAKxqbyNOH-ehsRljRAw0CSCQ6hk8TaouMtJcTuOM3whXDUU6x0jtuDbkOuvXZEKOJJ7N0BxgeO3-WPMuB663vLUUtFTUQZncEQ5pSiGeLKgA62Okc39THUMI-gjJY5PRA2_2Exp5WDk49Nt1fK7RYvOquMJOTON7dPP3Zw2ktdquOhg7K05ZCB2kwR5493ksTbmS5733YeAm__dmtB2elA4bpBs_PJCJag169P3RJ_6XE4u08skDcMGZUX5i_cBxR8Jg7If4jhWdI3hGcYN6b1YUmN_bEErt0oONbsRRsemnq6muBUv-SdZv8AP0e3frZfHB7St-LsQzfGWI2u2N-p-Qp_m00)

[API: aorta access token request](https://public.vzvz.nl/display/UBEBVLEL/Autorisatie+Server+Interfaces+-+0.7.x#AutorisatieServerInterfaces0.7.x-AORTATokenExchange)

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7fc5bd4f-7fff-d23f-5a16-edb4cc2907b5"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">1.2.1 Request aorta access token voor notificatie</span></h3><div dir="ltr" style="margin-left:0pt;" align="left">

Parameter | Cardinaliteit | Toelichting
-- | -- | --
grant_type | 1..1 | Vaste waarde "urn:ietf:params:oauth:grant-type:token-exchange"
client_id | 0..1 | Het appID van de client die een FHIR-interactie wil initiëren. Hoeft slechts te worden meegezonden, wanneer het niet is opgenomen in het actor_token. Vooralsnog daarom slechts van toepassing voor interacties vanuit een GBP.Formaat: "urn:oid:2.16.840.1.113883.2.4.6.6.<applicatie-id>".Vullen met 1 fixed appid van de applicatie Resource Broker Nuts in, die fungeert als GBZ-applicatie
audience | 1..1 | vullen met appid van receiver-aortaFormaat van een appID: "urn:oid:2.16.840.1.113883.2.4.6.6.<applicatie-id>".
requested_token_type | 1..1 | Vaste waarde "urn:ietf:params:oauth:token-type:jwt".
subject_token | 1..1 | Keuze hackathon: Subject-token vullen met transactie-token gesigned met UZI-pas. Zie tabel 1.2.2 request transactietoken.Uitleg:als subject-token is gevuld met transactie-token gesigned met URA dan is mandaat_token nodig.als subject-token is gevuld met transactie-token gesigned met UZI-pas dan is geen mandaat_token nodig.DXC kan zelf vooraf transactie-tokens aanmaken
subject_token_type | 1..1 | Vaste waarde "urn:ietf:params:oauth:token-type:saml2".
actor_token | 0..1 | Keuze hackathon: n/aNa hackathon: samen bepalen hoe de zekerheden die nu worden gecommuniceerd via de verschillende types token (o.a. subject, mandaat, inschrijving) het beste kunnen worden ingevuld, bijv. op basis van credentials.
actor_token_type | 0..1 | n/a
registration_token | 0..1 | Keuze hackathon: n/aNa hackathon: samen bepalen hoe de zekerheden die nu worden gecommuniceerd via de verschillende types token (o.a. subject, mandaat, inschrijving) het beste kunnen worden ingevuld, bijv. op basis van credentials.
registration_token_type | 0..1 | n/a
consent_token | 0..1 | n/a
consent_token_type | 0..1 | n/a
scope | 1..1 | Input:waarde uit Nuts Access Token Request: $.service (“bgz-sender”)scope:“create:Task:2.0:request~aorta.contextcode.BGZ~normaal".

</div></b><!--EndFragment-->
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a6ba7988-7fff-05b3-941c-acfc1d0ffe46"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">1.2.1 Request aorta access token voor notificatie</span></h3><div dir="ltr" style="margin-left:0pt;" align="left">

Parameter | Cardinaliteit | Toelichting
-- | -- | --
grant_type | 1..1 | Vaste waarde "urn:ietf:params:oauth:grant-type:token-exchange"
client_id | 0..1 | Het appID van de client die een FHIR-interactie wil initiëren. Hoeft slechts te worden meegezonden, wanneer het niet is opgenomen in het actor_token. Vooralsnog daarom slechts van toepassing voor interacties vanuit een GBP.Formaat: "urn:oid:2.16.840.1.113883.2.4.6.6.<applicatie-id>".Vullen met 1 fixed appid van de applicatie Resource Broker Nuts in, die fungeert als GBZ-applicatie
audience | 1..1 | vullen met appid van receiver-aortaFormaat van een appID: "urn:oid:2.16.840.1.113883.2.4.6.6.<applicatie-id>".
requested_token_type | 1..1 | Vaste waarde "urn:ietf:params:oauth:token-type:jwt".
subject_token | 1..1 | Keuze hackathon: Subject-token vullen met transactie-token gesigned met UZI-pas. Zie tabel 1.2.2 request transactietoken.Uitleg:als subject-token is gevuld met transactie-token gesigned met URA dan is mandaat_token nodig.als subject-token is gevuld met transactie-token gesigned met UZI-pas dan is geen mandaat_token nodig.DXC kan zelf vooraf transactie-tokens aanmaken
subject_token_type | 1..1 | Vaste waarde "urn:ietf:params:oauth:token-type:saml2".
actor_token | 0..1 | Keuze hackathon: n/aNa hackathon: samen bepalen hoe de zekerheden die nu worden gecommuniceerd via de verschillende types token (o.a. subject, mandaat, inschrijving) het beste kunnen worden ingevuld, bijv. op basis van credentials.
actor_token_type | 0..1 | n/a
registration_token | 0..1 | Keuze hackathon: n/aNa hackathon: samen bepalen hoe de zekerheden die nu worden gecommuniceerd via de verschillende types token (o.a. subject, mandaat, inschrijving) het beste kunnen worden ingevuld, bijv. op basis van credentials.
registration_token_type | 0..1 | n/a
consent_token | 0..1 | n/a
consent_token_type | 0..1 | n/a
scope | 1..1 | Input:waarde uit Nuts Access Token Request: $.service (“bgz-sender”)scope:“create:Task:2.0:request~aorta.contextcode.BGZ~normaal".

</div></b><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-46b8cfa1-7fff-f4dc-4921-365ada3df0f9"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">1.2.2 request transactietoken notificatie</span></h3><p dir="ltr" style="line-height:1.38;margin-top:8pt;margin-bottom:0pt;"><span style="font-size:10.5pt;font-family:Roboto,sans-serif;color:#003366;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Het AORTA transactietoken voor berichtauthenticatie is een SAML Assertion en bevat de volgende elementen en attributen:</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Element/@Attribuut | Cardinaliteit | Vaste waarde | Toelichting
-- | -- | -- | --
@ID | 1..1 | - | Unieke identificatie van de Assertion
@Version | 1..1 | "2.0" | Gebruikte SAML versie
@IssueInstant | 1..1 | - | Tijdstip van uitgifte van de Assertion.
Issuer | 1..1 | - | URA van de initiërende organisatie, d.w.z. de organisatie aan de start van de keten.Vullen met URA van sender-nuts (opgezocht via VzvzUraCredential)Formaat: "urn:oid:2.16.528.1.1007.3.3.<URA>"
Issuer.@Format | 1..1 | "urn:oasis:names:tc:SAML:2.0:nameid-format:entity" | fixed
Subject.NameID | 1..1 | - | Hackathon: van Test-UZI-pas MarvinBevat zowel de UZI van de geauthentiseerde zorgverlener/medewerker alsmede diens rolcode.Formaat: "<UZI-nummer>:<UZI-rolcode>"Wanneer de handtekening is geplaatst met een servercertificaat, dan moet dit veld worden leeggelaten.
Subject.SubjectConfirmation.@Method | 1..1 | "urn:oasis:names:tc:SAML:2.0:cm:holder-of-key" | fixed
Subject.SubjectConfirmation.SubjectConfirmationData.KeyInfo.X509Data | 1..1 | - | Hackathon: van Test-UZI-pas MarvinX.509 serial van de UZI-pas (zorgverlener of medewerker op naam) of van het servercertificaat waarmee de handtekening is geplaatst.
Conditions.@NotBefore | 1..1 | - | slim vullen obv praktijk hackathon
Conditions.@NotOnOrAfter | 1..1 | - | Mag maximaal 90 minuut na @NotBefore liggen.
Conditions.AudienceRestriction.Audience | 1..n | - | Keuze hackaton:urn:oid:2.16.840.1.113883.2.4.6.6.<applicatie-id van receiver-aorta>", en"urn:oid:2.16.840.1.113883.2.4.3.111.8.100"
AuthnStatement.@AuthnInstant | 1..1 | - | Tijdstip van authenticatie van de gebruiker (Subject) of applicatie.
AuthnStatement.AuthnContext.AuthnContextClassRef | 1..1 | Ingeval van ondertekening met pas: "urn:oasis:names:tc:SAML:2.0:ac:classes:SmartcardPKI"Ingeval van ondertekening met servercertificaat: "urn:oasis:names:tc:SAML:2.0:ac:classes:X509" | fixed
AttributeStatement | 1..1 |   | Zie onderstaande tabel.

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-dd9e4245-7fff-4d3f-1aa7-df1028f3def6"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">1.2.3 Attribute statement notificatie</span></h3><br /><div dir="ltr" style="margin-left:0pt;" align="left">

@Name | Cardinaliteit | AttributeValue
-- | -- | --
Vaste waarde | Toelichting
"patientIdentifier"was eerst “burgerservicenummer” | 0..1 | - | ID van de patiënt.Verplicht bij patiëntgebonden interacties. Anders afwezig."urn:oid:2.16.840.1.113883.2.4.6.3.<BSN>" waar komt die vandaan?keuze hackathon: in Nuts Access Token Request de AuthorizationCredential opnemenlater: op een andere manier het bsn kenbaar maken, bijv. “NutsBehandelovereenkomstCredential” opnemen
“messageIdRoot” | 1..1 | "2.16.840.1.113883.2.4.3.111.15.4" |  
“messageIdExt” | 1..1 | - | Marvin genereert uuid (rfc 4122)
“InteractionId” | 1..1 | - | “create:Task:2.0:request"
“contextCodeSystem” | 1..1 | "2.16.840.1.113883.2.4.3.111.15.1" |  
“contextCode” | 1..1 | - | “BGZ”
“autorisatieregel/context” | 0..1 | - | n/a
“applicationID” | 1..1 | - | appid van RB Nuts In

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-85148796-7fff-067c-52c8-0003b8e986dd"><h3 dir="ltr" style="line-height:1.38;margin-top:24pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Task in TA NP en in AoF 0.7</span></h3><p dir="ltr" style="line-height:1.38;margin-top:12pt;margin-bottom:12pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Onderstaande tabel bevat het profiel van de FHIR Task in de TA Notified Pull (initiële notificatie), in vergelijking tot de FHIR Task in AoF 0.7.</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

TA  Notified Pull (STU3) | AoF 0.7  (R4)
-- | --
Attribuut | Cardinaliteit | Vulling | Attribuut | Cardinaliteit | Vulling
status | 1..1 | requested | status | 1..1 | requested
intent | 1..1 | proposal | intent | 1..1 | proposal
code | 0..1 |   | code | 1..1 |  
code.coding.system | 1..1 | http://xxx.nl/fhir/CodeSystem/xxx | code.coding.system | 1..1 | http://vzvz.nl/fhir/CodeSystem/aorta-taskcode
code.coding.value | 1..1 | pull_notification | code.coding.value | 1..1 | notified_pull
for | 0..1 |   | for | 1..1 |  
for.identifier.system | 1..1 | http://fhir.nl/fhir/NamingSystem/bsn | for.identifier.system | 1..1 | http://fhir.nl/fhir/NamingSystem/bsn
for.identifier.value | 1..1 | BSN van patiënt | for.identifier.value | 1..1 | BSN van patiënt
requester | 1..1 |   | requester | 1..1 |  
requester.agent | 1..1 |   | requester.reference.type | 1..1 | Device
requester.agent.identifier | 1..1 | ID van Sender systeem. | requester.reference.value | 1..1 | Referentie naar http://vzvz.nl/fhir/StructureDefinition/nl-vzvz-Device instance die contained is opgenomen in de Task.
requester.onBehalfOf | 1..1 |   | owner | 1..1 |  
requester.onBehalfOf.identifier.system | 1..1 | Namespace van ID van Sender organisatie. | owner.identifier.system | 1..1 | http://fhir.nl/fhir/NamingSystem/ura
requester.onBehalfOf.identifier.value | 1..1 | ID van Sender organisatie. | owner.identifier.value | 1..1 | URA van Sender
restriction | 0..1 |   | restriction | 0..1 |  
restriction.period | 0..1 | Periode waarbinnen de pull mag worden uitgevoerd. | restriction.period | 0..1 | Periode waarbinnen de pull mag worden uitgevoerd.
input (consent_token) | 0..1 | The consent_token to be used when retrieving the data.Constraints:type.coding.system = "http://xxx.nl/fhir/CodeSystem/TaskParameterType".type.coding.code = "consent_token". | input (consent_token) | 1..1 | Constraints:type.coding.system = "http://vzvz.nl/fhir/CodeSystem/TaskParameterType".type.coding.code = "consent_token".VOORSTEL: vullen met did van NutsAuthorizationCredential
input (workflow-task) | 0..1 |   | N/A |   |  
input (query_resource) | 1..* | Constraints:type.coding.system = "http://xxx.nl/fhir/CodeSystem/TaskParameterType"type.coding.code = "query_resource"valueString format:[type]/[id], or[type]{?[parameters]}Where:type denotes a FHIR resourcetype;id represents a logical id of a FHIR resource instance;parameters can be added to refine a FHIR-search.A specific implementation can override the constraints for the type attribute with LOINC and/or SNOMED CT codes, if deemed necessary. | input (query_string) | 0..* | Constraints:type.coding.system = "http://vzvz.nl/fhir/CodeSystem/TaskParameterType".type.coding.code = "query_string".Het formaat van de valueString, zoals gebruikt voor input attributen van type "query_string" is als volgt:[appID]/[type]/[id], of[type]{?[parameters]}Waarbij [type] het FHIR resourcetype aangeeft.Middels [id] wordt de juiste resource instance geïdentificeerd.Bij FHIR-read interacties wordt de juiste GBZ-applicatie ook aangegeven middels [appID].Middels [parameters] kan de zoekopdracht worden verfijnd.
basedOn | 0..* | Referentie naar eventuele workflow Task. | N/A |   |  
groupIdentifier | 1..1 | Unique identifier of the data set that is made available. An update to an existing data set at the Sender (EHR) System triggers a new notification. Multiple notifications on the same data set must share one unique identifier so that the Receiver (EHR) System can identify them as relating to the same data set at the Sender (EHR) System. | N/A |   |  
identifier | 1..* | Business identifier of the task. This is a required field for traceability and cancellation of individual notifications. | N/A |   |  
definitionReference | 0..1 | Optional reference to an ActivityDefinition defining the activity that would be performed when retrieving the data. | N/A |   |  

</div></b><!--EndFragment-->
</body>
</html>

1.3 Pull van LSP naar Nuts

[Pull van LSP naar Nuts](https://www.planttext.com/?text=xLVDJkH64BxxAKhaa471ArXf4mK1sW72Bae4Q80v4A9LZrrZ6ZpTtkxs07F82-KnycAfQhSz7djO4N798PVHz4zLVLNzrOy_MYUCAsTv94gdLJcRe86TTpjHvAJB4JREYxaH6IgO2mKPPZX7PI7Lsa2AO311EKUp1HDvpniMLOfc8x8FKXN2Y1aSwgSBaQPIPV1XEuec-WasRhJ9X50JYNGP1kVAaVOCpUO6VFURpExSOLvYHF9E9h8Goi762AqkJO9mb4kaZS7JwILT5nPC0jgmdftjYAm3MGXcnZVZcrhZ9oEUEneFuMOOIrKfcKWLrBpVxjqRgoD_QwvgMpzsBWqfUaPQuIJ29HeA2IdtCXJND0Xzw08Sde-kXl5PwIpygei2SwLJ9CIV3AAA05PDD9VZ2wEVdhtsY-5bZUXzHs0KtkQCTDPtFdG0d5sJwKl_PZ0Oerdul_mCvuPVP8JfYf_LrRR6drVZK5suVBOEPnlXpayjj_VtuKgZ8vfmO9gGCR_GF1XvprGJsZW18adGMd3wWRRszwCeCxeiOBoyTrzAiWEYA4wFhISeuPgWCpYTCWvOhF1ipgGLER5QAeT696JPqd-MkXBsWU97N8eFw7SNFWkHaovw49cbB37LK4h7TtMWguAXFgaaoLeKvLeJF3OIx35Iz0unmbsWJ19PyEjBvTSy999Fg3RqXk-1JPxlb80JYhrgEq2eMwahYQ6YSOJOiKlnPaE_F2Lt39eKVotHKWA9CgLCId1_pyCxs09RJkunSHMqBRXLlvC9RSBw3qXKSsOJNP1aWqEhMAQnHNTm--TUGX729vSGL5uMfIcqHJqjBHviCbuIc0jwEPFG2Zo9QxGJB3ZoZvW_O9iYjWh3hHeCB-ER8UWfS2em5JTfbn_VQPArbYkDj33Gapa7NgRCBeztqrjJcYrpJV1BWfDRgEbnXwuM8gaP_oLrIWZZDnHdNqgdqcv144_9T0qb9a_eZKmfEKgrVau92roDwFoTt-M4O21-KH7xZlts1jgPGPGAQaAKscczIyOSH-bkaHZYd7AIT0mO80V47yJBaysWgHS100uMY-c2-Afddc94u3o5vWgzAgMjgubB-acFdCg4SSQkIg2URqsC7IjmHkT8iQQaVCG58K2okUek_ouqFlW2-0tFBGgJtC5uCLzS6t7KShyq8lIXhV2MrMgpKRXI6clczJNDABWfFJs5ulZqE6Xv2wfbkwnmrUkt8glrl0hREhfyRniTFbj2z2QMKZsax_dqsk8Iw1eE0IpexJAjivmBMj8Sh12YMX8VedKUrovtG3OvurEbNJIulRwXndKg79KygjZDyarLRasCo4sabaKTPAA5yJCHmIQBj6ay_zjyZRaOS1uEBqRHkXoaLCeWfq9AZioeioX9j7ZafikZshoax6MYD8LhMG-sVDMYAibdP5fPdyMLMj_pWi7pauvDojoPg9DpvM7ze1E_s7LimNheILhjxukVQRZJh8tq0OVwLP7sP0YT-rzPVfFT5DkTpCy0DD-SAkdattyP0d7o-NGKBtjrPypnpzkUSdZ8wGmHxLbbxQX2S-jkpyuFqFTrJT_rGoyfeR7srJh03y7rAxzAgDNZk5sTTTqELElUOB92fmJytmt-cztWzKMyMyPVG6T21VTK65PagH9xm5j3rdpK6sowyLf-hkp2L9j7ghbz-jMsWexM9qxSWxNNozc3RxQnb-ulOz3kPUsFftvkxVMGLxhQKalBNjgWBKEZhIlaCjTRXpwbLwj9wxGg4w6whXxsA-17-Ybd-Jy0)

1.4 Notificatie van sender-aorta naar receiver-nuts
[Notificatie van sender-aorta naar receiver-nuts](https://www.planttext.com/?text=fLR1Rjj64BtpAmRgeJ8g5dPGfuWW2Q7jrX7QM8Paww2q29RaI5vBscLtbugiGtyedv4Vo-noAL6aqnh8XH2vCszcthoPrLjjc3BvUXMmt4YHhsDKSFRpMH0ORbO8hL6sKMo10ZPCm08Nk46X8PLIGOgWC46-GTM1c3_Q3nf5YgeLw2KN6LDi3HToUylIb8i5d9y6GIotq9f9jM1Cn1p96DeZOGXzWUga1J_yoHSFvcALOq3-XYSyOy90QunQvYf1k5nnf0_jxN12vao3Ia0gYtDs6b1qe0W-p7GsdPM8ruezrH0lO1Q5N1GWCHSUvjLfmsugBftLHfInNjUC8c9FSSqCHvYW8ae8tFaGhwbtEgyvpKRZwp2wS6Ox5fTblAb1fmgrHcKPBA0Bt3JLtkENrxN2ez7uBWflSgFX3vbbk18oHMBYMY6A0E0OVsyStYgvVNBejz6ahFHLpM7iUtv3cANDUIs1ctiAFN5QWFOKrSxzjEqTATlfCQP7HHQcLSGQ2ON1v4aRNBUypQ-LVWjfI8ssqPJj_JZQApCKbeMrH0DIBe6wx5a7KZuJ7TXHnwI89LDEez7jsA5Qm23ez-6EN4dLje_x3jjnGBLK_D5EXf5BUlRxGH2G5djXEB3TxCBKcxXyxFZigh8dwuMIUROt8up7d5E1mB9iUFMZTZx4I8n6uNnk6QX1K3WAPfNGfTaqOvaRgc4evXBQ5BH3vHfKB35SYf2deKPp4ZZXs2HLqeNsiKMdYEqCxSDI4VWmrlmzOqj8f212p4TNzpDLi2GXmVfZdo8DGPUej4JzjaqUh0P8IF_ag6cKMPxIJ2VOxxdeWmxeF7x4n8Vem0TAK2h_zZTyKBZOl-X4PkJPh7JmrxyzIjNWrYGaBFkQvIgJ6kKyrpWu2TnebamqajEPhPEogvJpqGrBv_cW0nlrVuCwHabNGy4D__9PKT3Vtmt7uHwhBYydu2A9GcfMQIifYNExXPqI42hktAdcZkabpOBl7QstRYFEJz2iZLpiuORPUKhe3OhTI22q_LwC0MvNaXCjaXSwEQz2JAHbkAcNxSwR5hbvs46YY0LXE5jvAt0RZE9NjrMNhYUcaWUOxZQxUyKkzrxGpXNpbvUR0PxwjvCzuD7UAojh8gqfivGnMjTmDRpoAD-JrU6EBV8gtxytinBdHRavcfDAPYbFQKEL65Qo9NknfedreX_DxpL-Az4oqngsjxPBsFKw-8_ib5yXJWfH8PPYaDlsKsIH3moKYTJvEjm-NPXBzOckWgRyobWUet9ZXOsqUesP7JmRkcJWM_O73e8A1TMxi3bRlKRc1LRLwn3PUTF_Ytnb3Y6EPhrow4RwU9jKJeiruRVfyM6ArPrYD-1RUj2_pgy0)1.2.1 Request aorta access token voor notificatie
Parameter
Cardinaliteit
Toelichting
grant_type
1..1
Vaste waarde "urn:ietf:params:oauth:grant-type:token-exchange"
client_id
0..1
Het appID van de client die een FHIR-interactie wil initiëren. Hoeft slechts te worden meegezonden, wanneer het niet is opgenomen in het actor_token. Vooralsnog daarom slechts van toepassing voor interacties vanuit een GBP.
Formaat: "urn:oid:2.16.840.1.113883.2.4.6.6.<applicatie-id>".
Vullen met 1 fixed appid van de applicatie Resource Broker Nuts in, die fungeert als GBZ-applicatie
audience
1..1
vullen met appid van receiver-aorta
Formaat van een appID: "urn:oid:2.16.840.1.113883.2.4.6.6.<applicatie-id>".
requested_token_type 
1..1
Vaste waarde "urn:ietf:params:oauth:token-type:jwt".
subject_token
1..1
Keuze hackathon: Subject-token vullen met transactie-token gesigned met UZI-pas. Zie tabel [1.2.2 request transactietoken](https://docs.google.com/document/d/1QX9EWxHMctY9XK-skDlbKU1VvvhA9lG1AqCYyBNNjZs/edit#heading=h.bclp4hv0fbov).

Uitleg:
als subject-token is gevuld met transactie-token gesigned met URA dan is mandaat_token nodig.
als subject-token is gevuld met transactie-token gesigned met UZI-pas dan is geen mandaat_token nodig.

DXC kan zelf vooraf transactie-tokens aanmaken
subject_token_type  
1..1
Vaste waarde "urn:ietf:params:oauth:token-type:saml2". 
actor_token
0..1
Keuze hackathon: n/a
Na hackathon: samen bepalen hoe de zekerheden die nu worden gecommuniceerd via de verschillende types token (o.a. subject, mandaat, inschrijving) het beste kunnen worden ingevuld, bijv. op basis van credentials.
actor_token_type
0..1
n/a
registration_token
0..1
Keuze hackathon: n/a
Na hackathon: samen bepalen hoe de zekerheden die nu worden gecommuniceerd via de verschillende types token (o.a. subject, mandaat, inschrijving) het beste kunnen worden ingevuld, bijv. op basis van credentials.
registration_token_type
0..1
n/a
consent_token
0..1
n/a
consent_token_type
0..1
n/a
scope
1..1
Input:
waarde uit Nuts Access Token Request: $.service (“bgz-sender”)

scope:
“create:Task:2.0:request~aorta.contextcode.BGZ~normaal".