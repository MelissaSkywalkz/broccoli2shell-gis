# Patchkedjan: från rättat bibliotek till uppdaterad installation

**Källstatus: Safes CVE-specifika besked uppdaterades 23 november och granskades i tillhandahållen fulltext 24 november 2026. Esris besked uppdaterades 7 december och kontrollerades 9 december. Övriga huvudkällor och tidigare lokala kontroller behåller sina datum.** [Översikt](../README.md) · [Skydd](skydd.md)

```mermaid
flowchart LR
  A[Google Brotli, upstreamfix] --> B[Bygg av beroende: Node / Arrow / .NET / DuckDB / JNI]
  A --> C[Distribution med system-Brotli]
  B --> D[Produktsläpp eller containeravbild]
  C --> D
  D --> E[Installation / processomstart / ombyggnad]
  E --> F[Verifierad faktisk avkodare]
```

Brotli behöver rättas där den använda kopian levereras: i operativsystemets paket, i en runtime, i en produktrelease eller i en container. Att en produkt behöver uppdateras betyder inte att dess utvecklare orsakat upstreamfelet.

> [!WARNING]
> **En publicerad rättning är inte samma sak som en rättad installation.** Kontrollera vilken Brotli-kopia som används. Installera rätt produkt- eller paketrättning och verifiera den körande processen efter uppdateringen.

## Distributionsskillnader: Red Hat som exempel

I [Red Hats CVE-besked](https://access.redhat.com/security/cve/cve-2026-111497) skiljs mellan system-Brotli och kopior som följer med runtimepaket. Exempelvis använder **Node.js 24 i RHEL 8/9** en medföljande Brotli-kopia, medan **Node.js 22 i samma RHEL-grenar** använder systemets Brotli; paketförhållandena kan vara annorlunda i RHEL 10. En rättning av systempaketet behöver därför inte rätta den medföljande kopian. Följ den aktuella distributionens egen CVE-status och eventuella säkerhetsbackportar i stället för att tillämpa en generell Node- eller Brotli-versionsregel. Detta är distributionsspecifika fakta, inte ett besked om en viss driftsatt GIS-tjänst.

## Daterad rättningsstatus och produktbesked

Tabellen sammanfattar daterade rättningar och leverantörsbesked. De flesta produktuppgifter kontrollerades 8 till 10 november 2026. Node.js säkerhetsversioner från 11 november redovisas separat i samma tabell. Den visar inte vilken rättning som körs lokalt. Om ett CVE-specifikt rättat produktbygge inte kunnat verifieras i öppna källor kan det ändå finnas. Följ leverantörens råd och kontrollera den använda komponenten efter uppdatering.

| Komponent | Dokumenterad rättning eller leverantörsstatus | Villkor, nästa kontroll och källa |
| --- | --- | --- |
| **Google Brotli** | `1.0.10`, `1.1.1`, `1.2.1` per berörd gren | Grundfix; nås inte automatiskt av inbyggda kopior. [GitHub advisory](https://github.com/advisories/GHSA-9v8h-qqgm-4m35) |
| **Node.js uppströms** | Första Brotli-rättade: `22.23.4`, `24.22.1`, `26.12.1` (21 okt). Senare säkerhetsversioner: `22.23.5`, `24.22.3`, `26.13.1` (11 nov). | Version 24.22.1 hade en separat regression. Välj en senare säkerhetsuppdaterad version i den stödda grenen. Novemberutgåvorna rättar andra CVE:er. Vissa Linuxpaket använder system-Brotli och äldre grenar saknar uppströmsstöd. [Oktober](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases) · [November](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases) |
| **Microsoft .NET** | `8.0.33`, `9.0.22`, `10.0.14`; .NET 11-preview `RC3` | **Separat säkerhetsuppdatering 25 okt 2026**. Gäller de avkodningsvägar som Microsoft anger, **inte** varje `HttpClient`: ASP.NET Core request decompression och HTTP automatic response decompression är av som standard. Uppdatera rätt delad runtime och starta om; **self-contained/NativeAOT kräver ombyggnad och ny distribution**. **.NET Framework är inte berört av just denna advisory.** [Microsoft](https://github.com/dotnet/runtime/security/advisories/GHSA-p3jp-9v83-76w9) · [konkret kontroll](dataflode-till-patch.md#3-microsofts-net-rättning-vad-ska-uppdateras) |
| **PowerShell 7** | `7.4.22`, `7.5.13`, `7.6.9` (första rättade i grenarna enligt MSRC) | `Invoke-WebRequest` och `Invoke-RestMethod` i PowerShell 7 har automatisk Brotli-svarsavkodning på som standard. Uppdatera den **PowerShell-version som schemalagda skript faktiskt kör**. [MSRC](https://www.microsoft.com/en-us/msrc/blog/2026/10/patch-now-php2shell-brotli-emudhra-guidance-for-customers) · [dataflöde](dataflode-till-patch.md) |
| **Apache Arrow/PyArrow** | `26.0.1` uppdaterar medföljande Brotli i berörda PyArrow-wheels och R-binärer | Systemlänkade Arrow C++-byggen kan kräva separat system-Brotli. [Arrow](https://arrow.apache.org/blog/2026/11/03/26.0.1-release/) |
| **OSGeo4W Brotli** | `1.2.1-1` i paketarkivet per 10 nov | Rättat huvudpaket, inte bevis för alla DLL-kopior. [OSGeo4W Brotli](https://www.norbit.de/osgeo4w/v2/x86_64/release/brotli/) |
| **QGIS fristående Windows-MSI** | `3.44.15-2` och `4.2.3-2`, arkiverade 6 okt; Brotli 1.2.0 enligt installationskontroller | Ingen ny rättad fristående MSI verifierad 10 nov. Medföljande OSGeo4W Setup kan uppdatera paket i dess rot, men resultatet måste verifieras. [QGIS arkiv](https://qgis.org/downloads-list/) · [Setup-besked](https://trac.osgeo.org/osgeo4w/ticket/893#comment:2) |
| **GRASS i OSGeo4W** | Stabil `grass 8.5.0-1` från 12 juni; separat äldre Brotli-kopia observerad efter uppdatering av huvudpaketet | Varken `grass-dev` eller en ombyggd stabil version är verifierad som rättad. [GRASS arkiv](https://www.norbit.de/osgeo4w/v2/x86_64/release/grass/) · [GRASS byggskript](https://github.com/OSGeo/grass/blob/main/mswindows/osgeo4w/package.sh) |
| **Debian/Ubuntu** | Säkerhetsbackportar, versionsnummer skiljer sig | En äldre grundversion kan vara rättad. [Debian](https://security-tracker.debian.org/tracker/CVE-2026-111497) · [Ubuntu](https://ubuntu.com/security/CVE-2026-111497) |
| **Brotli4j** | `1.24.0`, inklusive relevanta `native-*` | Rättar medföljande native-kopia; systempaket hjälper inte ensamt. [Brotli4j](https://github.com/hyperxpro/Brotli4j/security/advisories/GHSA-x524-jrqf-vwq6) |
| **Python Brotli / brotlicffi** | PyPI `Brotli 1.2.1`, `brotlicffi 1.2.1.0` | Måste träffa den Pythonmiljö som programmet faktiskt använder. [GHSA](https://github.com/advisories/GHSA-9v8h-qqgm-4m35) |
| **3liz QGIS Server** | Avbild `4.2.3-1.9.7` enligt underhållaren 27 okt | Rättar dokumenterad `libbrotli1`-förekomst i den särskilda avbilden; andra images/versioner behöver eget underlag. [Issue #137](https://github.com/3liz/py-qgis-server/issues/137) |
| **ArcGIS Server** | Security 2026 Update 4 för 11.5, 12.0, 12.1 och 12.2 | Esris produktpatch för den identifierade Node.js-frågan, `BUG-000188308`. Välj rätt OS/produktversion. 12.2 bekräftad av Esri Japan 18 november. [Esri](https://support.esri.com/en-us/patches-updates/2026/arcgis-server-security-2026-update-4-patch) · [Esri Japan](https://support.esrij.com/news/38149) |
| **ArcGIS Mission Server** | Security 2026 Update 1 för 11.1, 11.3, 11.5, 12.0, 12.1 och 12.2 (ursprungligen 9 nov 2026) | Separat Esri-patch för Windows/Linux, `BUG-000188431`. 12.2 anges i Esris besked uppdaterat 17 november; 11.1 och 11.3 tillkom 24 november. Vid kontroll 28 november saknades separata nedladdningslänkar för 11.1 i patchens Windows- och Linux-tabeller; bekräfta tillgängligheten med Esri. [Esri](https://support.esri.com/en-us/patches-updates/2026/arcgis-mission-server-security-2026-update-1-patch) |
| **ArcGIS Enterprise SDK / Experience Builder** | Kundhanterad Node.js ska uppdateras enligt Esris instruktioner från 17 november | Skilj mellan produktpatchad ArcGIS Server och separata Node.js-installationer på applikationsservrar och utvecklingsdatorer. [Esri](https://www.esri.com/arcgis-blog/products/trust-arcgis/administration/brotli-vulnerabilities-broccoli2shell) |
| **ArcGIS Pro 3.5–3.7** | **3.7.4 tillgänglig; 3.5 och 3.6 väntar enligt besked 7 december** | ArcGIS Pro **3.8.1 och senare** klassificeras som **inte påverkade** och behöver enligt Esri ingen CVE-specifik Pro-patch. Separat .NET-runtime behöver bedömas utifrån faktisk installation. [Esri](https://www.esri.com/arcgis-blog/products/trust-arcgis/administration/brotli-vulnerabilities-broccoli2shell) |
| **FME Form/Flow** | **Delvis rättad:** 2026.3.2.0, 2026.2.1.3 och 2026.1.2.2 (19 november) med gemensam Brotli 1.2.1. DuckDB-rättning väntar enligt Safe 23 november. | Windows/macOS: medföljande Brotli. Linux: system-Brotli för HTTP och Parquet, men DuckDB har egen kopia. Följ Safes [CVE-besked](https://support.safe.com/hc/en-us/articles/50040725669517-Brotli-Decoder-CVE-2026-111497-Is-FME-Impacted) för både FME och DuckDB. |
| **DuckDB** | Upstream-ändring för inbyggd Brotli dokumenterad | Ett merge/issue bevisar inte att rättningen nått viss DuckDB-release eller FME-utgåva. [DuckDB](https://github.com/duckdb/duckdb/issues/27660) |
| **GeoServer/GeoWebCache, inklusive GDAL-tillägg** | Ingen generell CVE-produktpatch fastställd | Undersök aktiva Brotli4j/Jetty-tillägg **och eventuell ImageI/O-Ext GDAL/JNI-stapel i Tomcat**. `CURL_ENABLED=YES` visar cURL-stöd i GDAL, inte Brotli-användning eller CVE-exploatering. [GeoServer](geoserver.md) · [GeoServers GDAL-dokumentation](https://docs.geoserver.org/stable/en/user/data/raster/gdal/) |

**Kettle/Pentaho, Frends och Python:** en miljö med HTTP-klient ska **inte** få .NET-rättning per automatik. Följ **den faktiska körprocessen** och dess Java-/native-bibliotek, .NET-runtime eller Pythonhjul innan patch väljs. [Dataflöde till patch](dataflode-till-patch.md).

Safes CVE-specifika besked från 23 november bekräftar de tre byggnumren ovan. Tidigare novemberbyggen med andra säkerhetsfixar ska inte klassificeras som Brotli-rättade enbart på grund av dessa fixar. [Safes novemberartikel, Update 2](https://support.safe.com/hc/en-us/articles/46792031942029-FME-November-2026-Security-Updates).

**Källornas datum:** Esris artikel uppdaterades **20 november 2026** med ändrad status för ArcGIS Pro och ArcGIS Online, och 24 november med utökad Mission Server-status. Server-patchen publicerades 5 november. Microsofts .NET-besked publicerades **25 oktober**. Safes CVE-specifika artikel uppdaterades **23 november** och bekräftar rättade byggen från **19 november**, med kvarstående DuckDB-risk.

Installera leverantörens rekommenderade säkerhetsuppdatering utan att först försöka reproducera sårbarheten i produkten. Patchtillgänglighet och bekräftad exponering är separata uppgifter.

## Kontrollera rättad process, inte bara rättat paket

På Linux kan en distributionsuppdatering installera korrigerad `libbrotlidec` samtidigt som en **redan körande tjänst** fortfarande använder en tidigare laddad bibliotekskopia. En ansvarig administratör kan i en auktoriserad miljö kontrollera den aktuella processens laddade biblioteksfiler, exempelvis genom processkartläggning i `/proc/<PID>/maps` när åtkomst medges, och jämföra med distributionspaket, leverantörsbesked och eventuella backportar. En versionssträng på disk eller ett CVE-omnämnande i en paketlogg styrker inte ensamt vilken kod processen använder. En process som laddar biblioteket statiskt eller från en container kan kräva en annan inventeringsmetod.

Efter relevant uppdatering kan **omstart eller omdriftsättning** krävas. Kontrollera vilken process, containeravbild/digest och eventuella inbyggda kopior som verkligen används. Genomför inte automatiska omstarter eller installationer i produktion utan ordinarie driftbeslut. [Metod och bevisnivåer](metod.md).

## Varför kan en patch missa målet?

- **Rätt upstream, gammalt beroende:** Google har rättat Brotli, men ett nedströmsprojekt har ännu inte byggt om sitt bibliotek eller publicerat en ny produkt.
- **Rätt systembibliotek, gammal inbyggd kopia:** systemet uppdateras men Arrow-wheel, DuckDB, Node, .NET eller native-JAR innehåller en separat avkodare.
- **Rättat paket, gammal process:** tjänsten startades inte om och kan fortsätta använda redan laddad kod.
- **Rättad basavbild, gammal container:** den driftsatta avbilden har fortfarande ett gammalt innehåll eller en äldre digest.
- **Fel miljö:** system-Python uppdateras, men QGIS eller ArcGIS använder egen Python/conda-runtime; PATH pekar mot en annan Node-exekverbar fil än den som kör servern.

Om GeoServer använder separat native GDAL eller andra tillägg behöver deras Brotli-beroenden kontrolleras var för sig. En uppgradering av GeoServer eller Java verifierar inte en eventuell medföljande Brotli-kopia. [GeoServer: beroenden och avgränsningar](geoserver.md).

## Tre separata statusar

1. **Upstream-fix finns:** grundkomponenten har rättats; det säger inget ensamt om den färdiga produkten.
2. **Produkt-/distributionsrättning finns:** leverantören har publicerat en rättning för angiven version och plattform. Där rättningen inte kunnat verifieras i öppet underlag, skriv **”CVE-specifik rättning inte verifierad här”**, inte ”ingen rättning finns”.
3. **Installationen är verifierat rättad:** den faktiskt körande avkodaren använder rättad kod efter driftsättning/omstart; detta kräver lokal kontroll.

Ingen allmän repo-text kan bekräfta punkt 3 för alla läsare. Om patch saknas behöver den ansvariga välja tillfällig riskbegränsning utifrån *den faktiska attackvägen*, inte bara en nätverksbrandvägg. [Skydd](skydd.md).

**Ytterligare Esri-rättningar:** Esris besked uppdaterat 7 december anger även att Enterprise 12.1 på Kubernetes är påverkat före Update 5, att Survey123 Website Installer är påverkat före 3.26.1 och att ArcGIS Pro-runtime i Enterprise fortfarande väntar på patch. Kontrollera faktiskt driftsatt version och runtime. [Esri](https://www.esri.com/arcgis-blog/products/trust-arcgis/administration/brotli-vulnerabilities-broccoli2shell).

**Qt Network:** Qt bekräftade 3 december 2026 att Qt Network från Qt 6.0 påverkas när det använder ett sårbart Brotli-bibliotek. Uppdatera biblioteket i distributionsmiljön till en rättad version (Qt rekommenderar 1.2.1 eller senare). Status före Qt 6.0 är okänd. Detta bekräftar inte att en viss QGIS-distribution använder den berörda nätverksvägen eller att WMS/WFS kan utlösa CVE:n. [Qt:s säkerhetsbesked](https://www.qt.io/blog/security-advisory-cve-2026-111497-qt).
