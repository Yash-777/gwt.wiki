> [Electronic Data Interchange (EDI) Library](https://www.entsoe.eu/publications/electronic-data-interchange-edi-library/)

 * [SCHEDULE DOCUMENT
UML MODEL AND SCHEMA - PDF](https://eepublicdownloads.azureedge.net/clean-documents/EDI/Library/cim_based/schema/Schedule%20document%20uml%20model%20and%20schema%20v1.1.pdf)
 * [Nomination of Schedules in Germany
using the ENTSO-E Scheduling System (ESS) - PDF V2](https://www.tennet.eu/fileadmin/user_upload/The_Electricity_Market/German_Market/Balance_groups/Schedules/ess_vorgaben_in_deutschland_v2r1_english.PDF)
 * [Nomination of schedules
in Germany - PDF V1](https://www.tennet.eu/fileadmin/user_upload/The_Electricity_Market/German_Market/Balance_groups/Schedules/Reading_Help_Nomination_of_schedules_in_Germany.pdf)
 

XSI - XML Schema instance namespace, The `xsi:noNemaspaceSchemaLocation` and `xsi:schemaLocation` attributes are used to associate XML Schemas with XML documents.

 * [Excluding one node from a for-each loop XSLT](https://stackoverflow.com/questions/37563005/excluding-one-node-from-a-for-each-loop-xslt)

#### InHouse XML example it copied form [Tennet German_Market User Guide](https://www.tennet.eu/fileadmin/user_upload/The_Electricity_Market/German_Market/Balance_groups/Schedules/Users_Guide_to_Scheduling_in_CEE_Region_1_3.pdf)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="schedule-document.xsl"?>
<ScheduleMessage DtdRelease="x" DtdVersion="y">
  <MessageIdentification v="C_20071119"/>
  <MessageVersion v="1"/>
  <MessageType v="A01"/>
  <ProcessType v="A01"/>
  <ScheduleClassificationType v="A01"/>
  <SenderIdentification codingScheme="A01" v="EIC of ITR"/>
  <SenderRole v="A01"/>
  <ReceiverIdentification codingScheme="A01" v="10XCZ-CEPS-GRIDE"/>
  <ReceiverRole v="A04"/>
  <MessageDateTime v="2007-11-19T10:22:25Z"/>
  <ScheduleTimeInterval v="2007-11-18T23:00Z/2007-11-19T23:00Z"/>
  <ScheduleTimeSeries>
    <SendersTimeSeriesIdentification v="SCHEDULE_35240"/>
    <SendersTimeSeriesVersion v="2"/>
    <BusinessType v="A03"/>
    <Product v="8716867000016"/>
    <ObjectAggregation v="A01"/>
    <InArea codingScheme="A01" v="10YCZ-CEPS-----N"/>
    <OutArea codingScheme="A01" v="10YAT-APG------L"/>
    <InParty codingScheme="A01" v="11XCEZ-CZ------1"/>
    <OutParty codingScheme="A01" v="11XEDFTRADING--G"/>
    <CapacityContractType v="A04"/>
    <CapacityAgreementIdentification v="ATCZ001122"/>
    <MeasurementUnit v="MAW"/>
    <Period>
      <TimeInterval v="2007-11-18T23:00Z/2007-11-19T23:00Z"/>
      <Resolution v="PT15M"/>
      <Interval>
        <Pos v="1"/>
        <Qty v="0.000"/>
      </Interval>
      <!-- PT15M - 96 Positions -->
      <Interval>
        <Pos v="96"/>
        <Qty v="0.000"/>
      </Interval>
    </Period>
  </ScheduleTimeSeries>
  <ScheduleTimeSeries>
    <SendersTimeSeriesIdentification v="SCHEDULE_35240"/>
    <SendersTimeSeriesVersion v="1"/>
    <BusinessType v="A03"/>
    <Product v="8716867000016"/>
    <ObjectAggregation v="A01"/>
    <InArea codingScheme="A01" v="10YAT-APG------L"/>
    <OutArea codingScheme="A01" v="10YCZ-CEPS-----N"/>
    <InParty codingScheme="A01" v="11XEDFTRADING--G"/>
    <OutParty codingScheme="A01" v="11XCEZ-CZ------1"/>
    <CapacityContractType v="A04"/>
    <CapacityAgreementIdentification v="ATCZ001123"/>
    <MeasurementUnit v="MAW"/>
    <Period>
      <TimeInterval v="2007-11-18T23:00Z/2007-11-19T23:00Z"/>
      <Resolution v="PT15M"/>
      <Interval>
        <Pos v="1"/>
        <Qty v="0.000"/>
      </Interval>
      <!-- PT15M - 96 Positions -->
      <Interval>
        <Pos v="96"/>
        <Qty v="0.000"/>
      </Interval>
    </Period>
  </ScheduleTimeSeries>
</ScheduleMessage>
```

#### XSL Market Converter ETSO

```xml
<?xml version="1.0" encoding="ISO-8859-15"?>
<xsl:stylesheet version="1.0"
  xmlns="urn:iec62325.351:tc57wg16:451-2:scheduledocument:5:1" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
  xmlns:test="http://www.test.com/3.0/inhouse"
  exclude-result-prefixes="test xsl">
  <xsl:output method="xml" indent="yes" />
  <xsl:decimal-format name="de" decimal-separator="," grouping-separator="." />
  <xsl:template match="/">
    <xsl:apply-templates />
  </xsl:template>
  <xsl:template match="ScheduleMessage">
    <Schedule_MarketDocument xmlns="urn:iec62325.351:tc57wg16:451-2:scheduledocument:5:1"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="urn:iec62325.351:tc57wg16:451-2:scheduledocument:5:1 iec62325-451-2-schedule_v5_1.xsd">
      <mRID>
        <xsl:value-of select="MessageIdentification/@v" />
      </mRID>
      <revisionNumber>
        <xsl:value-of select="MessageVersion/@v" />
      </revisionNumber>
      <type>
        <xsl:value-of select="MessageType/@v" />
      </type>
      <process.processType>
        <xsl:value-of select="ProcessType/@v" />
      </process.processType>
      <process.classificationType>
        <xsl:value-of select="ScheduleClassificationType/@v" />
      </process.classificationType>
      <sender_MarketParticipant.mRID>
        <xsl:attribute name="codingScheme">
          <xsl:value-of
            select="SenderIdentification/@codingScheme" />
        </xsl:attribute>
        <xsl:value-of select="SenderIdentification/@v" />
      </sender_MarketParticipant.mRID>
      <sender_MarketParticipant.marketRole.type>
        <xsl:value-of select="SenderRole/@v" />
      </sender_MarketParticipant.marketRole.type>
      <receiver_MarketParticipant.mRID>
        <xsl:attribute name="codingScheme">
          <xsl:value-of
            select="ReceiverIdentification/@codingScheme" />
        </xsl:attribute>
        <xsl:value-of select="ReceiverIdentification/@v" />
      </receiver_MarketParticipant.mRID>
      <receiver_MarketParticipant.marketRole.type>
        <xsl:value-of select="ReceiverRole/@v" />
      </receiver_MarketParticipant.marketRole.type>
      <createdDateTime>
        <xsl:value-of select="MessageDateTime/@v" />
      </createdDateTime>
      <schedule_Time_Period.timeInterval>
        <start>
          <xsl:value-of select="ScheduleTimeInterval/@v" />
        </start>
        <end>
          <xsl:value-of select="ScheduleTimeInterval/@v" />
        </end>
      </schedule_Time_Period.timeInterval>
      <domain.mRID>
        <xsl:attribute name="codingScheme">
          <xsl:value-of select="Domain/@codingScheme" />
        </xsl:attribute>
        <xsl:value-of select="Domain/@v" />
      </domain.mRID>
      <!-- not used -->
      <xsl:if test="SubjectParty/@v!=''">
        <subject_MarketParticipant.mRID>
          <xsl:attribute name="codingScheme">
            <xsl:value-of
              select="SubjectParty/@codingScheme" />
          </xsl:attribute>
          <xsl:value-of select="SubjectParty/@v" />
        </subject_MarketParticipant.mRID>
      </xsl:if>
      <!-- not used -->
      <xsl:if test="SubjectRole/@v!=''">
        <subject_MarketParticipant.marketRole.type>
          <xsl:value-of select="SubjectRole/@v" />
        </subject_MarketParticipant.marketRole.type>
      </xsl:if>
      <xsl:apply-templates select="ScheduleTimeSeries" />
    </Schedule_MarketDocument>
  </xsl:template>
  <xsl:template match="ScheduleTimeSeries">
    <!-- <xsl:if test="test:EST-specific/test:Comment4/@v = ''"> -->
    <xsl:if test="SendersTimeSeriesVersion/@v = ../MessageVersion/@v">
      <TimeSeries>
        <mRID>
          <xsl:value-of select="SendersTimeSeriesIdentification/@v" />
        </mRID>
        <version>
          <xsl:value-of select="SendersTimeSeriesVersion/@v" />
        </version>
        <businessType>
          <xsl:value-of select="BusinessType/@v" />
        </businessType>
        <product>
          <xsl:value-of select="Product/@v" />
        </product>
        <objectAggregation>
          <xsl:value-of select="ObjectAggregation/@v" />
        </objectAggregation>
        <!-- not used -->
        <xsl:if test="InArea/@v!=''">
          <in_Domain.mRID>
            <xsl:attribute name="codingScheme">
              <xsl:value-of
                select="InArea/@codingScheme" />
            </xsl:attribute>
            <xsl:value-of select="InArea/@v" />
          </in_Domain.mRID>
        </xsl:if>
        <!-- not used -->
        <xsl:if test="OutArea/@v!=''">
          <out_Domain.mRID>
            <xsl:attribute name="codingScheme">
              <xsl:value-of
                select="OutArea/@codingScheme" />
            </xsl:attribute>
            <xsl:value-of select="OutArea/@v" />
          </out_Domain.mRID>
        </xsl:if>
        <!-- not used -->
        <xsl:if test="MeteringPointIdentification/@v!=''">
          <marketEvaluationPoint.mRID>
            <xsl:attribute name="codingScheme">
              <xsl:value-of
                select="MeteringPointIdentification/@codingScheme" />
            </xsl:attribute>
            <xsl:value-of select="MeteringPointIdentification/@v" />
          </marketEvaluationPoint.mRID>
        </xsl:if>
        <xsl:if test="InParty/@v!='' and ((ObjectAggregation/@v='A02' and InParty/@v='11XCEZ-CZ------1') or ObjectAggregation/@v!='A02')">
          <in_MarketParticipant.mRID>
            <xsl:attribute name="codingScheme">
              <xsl:value-of
                select="InParty/@codingScheme" />
            </xsl:attribute>
            <xsl:value-of select="InParty/@v" />
          </in_MarketParticipant.mRID>
        </xsl:if>
        <xsl:if test="OutParty/@v!='' and ((ObjectAggregation/@v='A02' and OutParty/@v='11XEDFTRADING--G') or ObjectAggregation/@v!='A02')">
          <out_MarketParticipant.mRID>
            <xsl:attribute name="codingScheme">
              <xsl:value-of
                select="OutParty/@codingScheme" />
            </xsl:attribute>
            <xsl:value-of select="OutParty/@v" />
          </out_MarketParticipant.mRID>
        </xsl:if>
        <!-- not used -->
        <xsl:if test="CapacityContractType/@v!=''">
          <marketAgreement.type>
            <xsl:value-of select="CapacityContractType/@v" />
          </marketAgreement.type>
        </xsl:if>
        <!-- not used -->
        <xsl:if test="CapacityAgreementIdentification/@v!=''">
          <marketAgreement.mRID>
            <xsl:value-of select="CapacityAgreementIdentification/@v" />
          </marketAgreement.mRID>
        </xsl:if>
        <!-- In PDF DOC says measure_Unit.name -->
        <xsl:if test="MeasurementUnit/@v">
          <measurement_Unit.name>
            <xsl:value-of select="MeasurementUnit/@v" />
          </measurement_Unit.name>
        </xsl:if>
        <xsl:apply-templates select="Period" />
      </TimeSeries>
    </xsl:if>
  </xsl:template>
  <xsl:template match="Period">
    <Period>
      <timeInterval>
        <start>
          <xsl:value-of select="TimeInterval/@v" />
        </start>
        <end>
          <xsl:value-of select="TimeInterval/@v" />
        </end>
      </timeInterval>
      <resolution>
        <xsl:value-of select="Resolution/@v" />
      </resolution>
      <xsl:apply-templates select="Interval" />
      <xsl:if test="ReasonCode/@v!=''">
        <Reason>
          <code>
            <xsl:value-of select="ReasonCode/@v" />
          </code>
          <text>
            <xsl:value-of select="ReasonText/@v" />
          </text>
        </Reason>
      </xsl:if>
    </Period>
  </xsl:template>
  <xsl:template match="Interval">
    <!--<xsl:if test="number(substring-before(StartTime/@v,':')) &gt;= 
      number(substring-before('{$GateStartTime}',':'))"> -->
    <Point>
      <position>
        <xsl:value-of select="Pos/@v" />
      </position>
      <xsl:choose>
        <xsl:when test="Qty/@v>0">
          <quantity>
            <xsl:value-of select="format-number(Qty/@v,'#.##')" />
          </quantity>
        </xsl:when>
        <xsl:otherwise>
          <quantity>
            <xsl:value-of select="0" />
          </quantity>
        </xsl:otherwise>
      </xsl:choose>
    </Point>
  </xsl:template>
</xsl:stylesheet>
```

---

```xml

NOTE: for Vlaue attribute: `value="{MessageIdentification/@v}` and for xsl:value-of select attribute: `select="MessageIdentification/@v"`

XML
<MessageIdentification v="C_20071119"/>
<Qlty v="20.070"/>
XSL:
<mRID value="{MessageIdentification/@v}-Append"/>
<mRID-ValueOf> <xsl:value-of select="MessageIdentification/@v" /> </mRID-ValueOf>
<mRID-ConcatValueOf> <xsl:value-of select="concat('Append-',MessageIdentification/@v)" /> </mRID-ConcatValueOf>
<mRID-ConcatTranslateValueOf> <xsl:value-of select="concat('Append-',translate(MessageIdentification/@v, '_', '-' ))" /> </mRID-ConcatTranslateValueOf>
<mRID-Substring value="{substring(MessageIdentification/@v, 3, 2)}" />
<mRID-SubstringBefore> <xsl:value-of select="substring-before(MessageIdentification/@v, '07')" /> </mRID-SubstringBefore>
<quantity>
	<!-- <xsl:value-of select="format-number(ScheduleTimeSeries[1]/Period/Interval[1]/Qty/@v,'#.##')" /> -->
	<xsl:value-of select="format-number(Qlty/@v,'#.##')" />
</quantity>

Output:
<mRID value="C_20071119-Append"/>
<mRID-ValueOf>C_20071119</mRID-ValueOf>
<mRID-ConcatValueOf>Append-C_20071119</mRID-ConcatValueOf>	
<mRID-ConcatTranslateValueOf>Append-C-20071119</mRID-ConcatTranslateValueOf>
<mRID-Substring value="20"/>
<mRID-SubstringBefore>C_20</mRID-SubstringBefore>
<quantity>2.0</quantity> <!-- <quantity 20.070>20.07</quantity> <quantity 20.0070>20.01</quantity> -->

XSL:
<!-- xsl:variable of an XLS temparary variable -->
<xsl:variable name="TempValue" select="'A02'"/>
<mRID-VariableValue value="{$TempValue}"/>
<mRID-VariableValueOf> <xsl:value-of select="$TempValue" /> </mRID-VariableValueOf>
Output:
<mRID-VariableValue value="A02"/>
<mRID-VariableValueOf>A02</mRID-VariableValueOf>

XSL:
<!-- xsl:attribute of an XML Element with count equals(=)/ notequals(!=) / greaterthan(&gt;) value -->
<mRID-attributes>
	<xsl:attribute name="attr1">
		<xsl:value-of select="$TempValue"/>
	</xsl:attribute>
</mRID-attributes>

<PeriodLength>
	<xsl:attribute name="ScheduleTimeSeries-Period-Resolution">
		<xsl:if test="count(ScheduleTimeSeries[1]/Period/Interval) = 24">
			<!-- <xsl:value-of select="'PT60M'"/> -->
			<xsl:value-of select="ScheduleTimeSeries[1]/Period/Resolution/@v"/>
		</xsl:if>

		<xsl:if test="count(ScheduleTimeSeries[1]/Period/Interval) &gt; 24">
			<xsl:value-of select="'PT15M'"/>
		</xsl:if>
	</xsl:attribute>
</PeriodLength>
output:
<mRID-attributes attr1="A02"/>
<PeriodLength ScheduleTimeSeries-Period-Resolution="PT60M"/>

XML:
 <PeriodParams />
XSL:
<!-- Templates with parameters -->
<xsl:apply-templates select="PeriodParams">
	<xsl:with-param name="param1" select="$TempValue"/>
	<xsl:with-param name="param2" select="'777'"/>
</xsl:apply-templates>

<xsl:template match="PeriodParams">
	<xsl:param name="param1"/>
	<xsl:param name="param2"/>

	<templateParams>
		<xsl:attribute name="attr1">
			<xsl:value-of select="concat($param1,$param2)"/>
		</xsl:attribute>
	</templateParams>
</xsl:template>	
Output:
<templateParams attr1="A02777"/>
```