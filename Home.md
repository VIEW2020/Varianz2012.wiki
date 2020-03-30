<p>As part of VIEW's drive toward machine learning in CVD risk prediction, the team began a research collaboration with Sebastiano Barbieri and Louisa Jorm from the University of New South Wales in December 2019. The initial project aim to establish baseline survival models using a 2012 VARIANZ population. Suneela Mehta from VIEW will update the 2006 VARIANZ policy equation using the prior statistical learning method, whereas Sebastiano will aim to create a survival model using a deep learning method. Further, Sebastiano aims to explore additional risk factors and predictors as part of a deep learning pipeline, and determine the added effects of prior unknown variables.</p>
<h3>Data Management</h3>
<p>The initial raw VARIANZ dataset contained <span>3,972,777 </span>individuals. Using the latest primary / secondary mapping provided in the NHI by MoH (August 2019), duplicate ENHIs were removed (where multiple secondary keys were mapped to a single primary key). The following steps were taken to remove cohort members deemed necessary to ensure quality. In total, 2,012,706 people were removed. The study consists of 5 years of follow-up with the end-of-study at 2017-12-31.</p>


<table>
  <colgroup>
    <col/>
    <col/>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th class="numberingColumn">
        <br/>
      </th>
      <th>Process</th>
      <th>n</th>
    </tr>
    <tr>
      <td class="numberingColumn">1</td>
      <td>Remove people with missing enriched meshblocks</td>
      <td>-379</td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">2</td>
      <td colspan="1">Remove people outside of 30 - 74 years of age</td>
      <td colspan="1">-1850129</td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">3</td>
      <td colspan="1">Remove people who died before time zero</td>
      <td colspan="1">-9875</td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">4</td>
      <td colspan="1">Remove people without a valid NZDep score</td>
      <td colspan="1">-3689</td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">5</td>
      <td colspan="1">Remove people with dispensing 28 days after death</td>
      <td colspan="1">-692</td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">6</td>
      <td colspan="1">Remove people with a history of CVD admission</td>
      <td colspan="1">
        <p>-128816 </p>
      </td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">7</td>
      <td colspan="1">Remove people with 3x loop-diuretics in last 5 years</td>
      <td colspan="1">
        <p>-19090</p>
      </td>
    </tr>
    <tr>
      <td class="numberingColumn" colspan="1">8</td>
      <td colspan="1">Remove people with unknown gender "U"</td>
      <td colspan="1">-36</td>
    </tr>
  </tbody>
</table>
<h3 class="auto-cursor-target">Core Dataset</h3>
<table class="fixed-table">
  <colgroup>
    <col style="width: 133.0px;"/>
    <col style="width: 133.0px;"/>
    <col style="width: 231.0px;"/>
    <col style="width: 445.0px;"/>
  </colgroup>
  <tbody>
    <tr>
      <th>Class</th>
      <th colspan="1">Variable</th>
      <th colspan="1">Name</th>
      <th colspan="1">Notes</th>
    </tr>
    <tr>
      <td rowspan="6">Demographic<br/>
        <br/>
        <br/>
        <br/>
        <br/>
      </td>
      <td colspan="1">Age</td>
      <td colspan="1">nhi_age</td>
      <td colspan="1">
        <ul>
          <li>Age in years, 30 - 74 only, as at 2012-12-31</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Gender</td>
      <td colspan="1">gender_code</td>
      <td colspan="1">
        <ul>
          <li>Male encoded as 1 and female 0</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Ethnicity</td>
      <td colspan="1">en_prtsd_eth</td>
      <td colspan="1">
        <ul>
          <li>1 = NZ European</li>
          <li>2 = Maori</li>
          <li>3 = Pacific</li>
          <li>4 = Other Asian</li>
          <li>42 = Chinese</li>
          <li>43 = Indian</li>
          <li>5 = MELAA</li>
          <li>9 = Other or unknown</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">NZ Deprivation</td>
      <td colspan="1">en_nzdep_q</td>
      <td colspan="1">
        <ul>
          <li>Meshblock converted to are level deprivation using NZDep Index 2012</li>
          <li>Aggregated to quintiles</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Date of Death</td>
      <td colspan="1">en_dod</td>
      <td colspan="1">
        <ul>
          <li>Date of death included only during 5 year follow-up</li>
          <li>
            <span>end-of-study at 2017-12-31</span>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">End of follow up</td>
      <td colspan="1">end_fu_date</td>
      <td colspan="1">
        <ul>
          <li>Time to event, death, or end-of-study</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td rowspan="3">Admission History<br/>
        <br/>
      </td>
      <td colspan="1">Diabetes history</td>
      <td colspan="1">
        <p>hx_diabetes</p>
        <p>
          <span>hx_vdr_diabetes<sup>(1)</sup>
          </span>
        </p>
      </td>
      <td rowspan="2">
        <ul>
          <li>History look-back to 1988 for any diagnosis</li>
          <li>Includes only public hospitalisations</li>
          <li>ICD-9 clinical codes forward mapped to ICD-10<br/>
            <br/>
          </li>
        </ul>
        <ol>
          <li>History of diabetes established using the Virtual Diabetes Registry; not NMDS admissions</li>
          <li>History of hospitalised atrial fibrillation. AF is not part of the CVD definition</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td colspan="1">Atrial fibrillation history</td>
      <td colspan="1">hx_af<sup>(2)</sup>
      </td>
    </tr>
    <tr>
      <td colspan="1">Charlson comorbidity index</td>
      <td colspan="1">
        <p>cmi_charlson_score_5yr</p>
        <p>cmi_charlson_score_5yr_nodiab</p>
      </td>
      <td colspan="1">
        <ul>
          <li>Looks back 5 years</li>
          <li>
            <em>_nodiab</em> indicates the removal of diabetes with end organ damage from the equation</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td rowspan="4">Hospitalised Outcomes<br/>
        <br/>
        <br/>
      </td>
      <td colspan="1">CVD outcome</td>
      <td colspan="1">
        <p>out_broad_cvd</p>
        <p>out_broad_cvd_adm_date</p>
      </td>
      <td rowspan="2">
        <ul>
          <li>CVD and diabetes outcomes during the 5 year follow-up period</li>
          <li>Binary flag indicates TRUE (1) or FALSE (0)</li>
          <li>Supplementary date indicates date of first event during follow-up</li>
          <li>Date of first CVD event used to establish end of follow up</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Diabetes outcome</td>
      <td colspan="1">
        <p>out_diabetes</p>
        <p>out_diabetes_adm_date</p>
        <p>
          <br/>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">CVD within 28 days of death</td>
      <td colspan="1">
        <p>out_fatal_28d_cvd_adm</p>
        <p>out_fatal_28d_cvd_adm_type</p>
        <p>out_fatal_28d_cvd_adm_typedate</p>
      </td>
      <td colspan="1">
        <ul>
          <li>CVD event within 28 days of death</li>
          <li>Binary flag indicates TRUE (1) or FALSE (0)</li>
          <li>Type of CVD labelled (event prioritisation protocol applied. See below:)</li>
          <li>Supplementary date of the first CVD event within the 28 day period</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Episode of care admissions</td>
      <td colspan="1">
        <p>out_total_eoc_count</p>
        <p>out_broad_cvd_eoc_count</p>
        <p>out_non_cvd_eoc_count</p>
      </td>
      <td colspan="1">
        <ul>
          <li>Bundling of event records applied to obtain episode of care with <em>lag</em> set to 1 day (<a href="https://github.com/billy-nz/Allie">see Github</a>)</li>
          <li>Counts number of EOCs within follow-up period, EOCs containing at least one CVD event, and EOCs without any CVD</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Mortality</td>
      <td colspan="1">Death specific outcomes</td>
      <td colspan="1">
        <p>mortality_broad_cvd_with_other</p>
        <p>mortality_non_cvd</p>
        <p>mortality_uncoded</p>
        <p>mortality_all_cause</p>
        <p>mortality_ud_label</p>
      </td>
      <td colspan="1">
        <ul>
          <li>Data drawn exclusively from the mortality collection</li>
          <li>Mostly used as component variable for the <a href="https://wiki.auckland.ac.nz/display/VIEW/Improved+Variables#ImprovedVariables-FatalOutcomes">improved fatal outcomes</a>
          </li>
          <li>
            <p>UD label indicates underlying cause of death: 1) Dementia, 2) CDOP, 3) Colon Cancer, 4) Diabetes, 5) Unintentional Injuries 6) Other</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Improved variables</td>
      <td colspan="1">Improved fatal outcomes</td>
      <td colspan="1">
        <p>imp_fatal_cvd</p>
        <p>imp_fatal_non_cvd</p>
        <p>imp_fatal_uncoded_death</p>
      </td>
      <td colspan="1">
        <a href="https://wiki.auckland.ac.nz/display/VIEW/Improved+Variables#ImprovedVariables-FatalOutcomes">See improved fatal outcomes</a>
      </td>
    </tr>
    <tr>
      <td rowspan="7">Treatment<br/>
        <br/>
        <br/>
        <br/>
        <br/>
        <br/>
      </td>
      <td colspan="1">Antiplatelets</td>
      <td colspan="1">
        <p>ph_antiplatelets_prior_6mths</p>
        <p>ph_antiplatelets_prior_1yr</p>
      </td>
      <td rowspan="5">
        <ul>
          <li>Antiplatelets include Aspirin, Clopidogrel, Ticagreglor, and other antiplatelets</li>
          <li>Anticoagulants include Warfarin and other anticoagulants</li>
          <li>Lipid lowering drugs include Statins and other lipid lowering drugs</li>
          <li>Blood pressure lowering drugs include ACE Inhibitor, ARB, Beta blocker, Calcium Channel Blocker, Thiazides, and other BP lowering drugs</li>
          <li>Antidiabetes drugs include insulin Metformin, and other Oral Hypoglycaemic drugs</li>
          <li>182 day lookback from index time-point indicated by<em> _6mths</em>
          </li>
          <li>365 day lookback from index time-point indicated by <em>_1yr</em>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Anticoagulants</td>
      <td colspan="1">
        <p>ph_anticoagulants_prior_6mths</p>
        <p>ph_anticoagulants_prior_1yr</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>Lipid lowering drugs</p>
      </td>
      <td colspan="1">
        <p>ph_lipid_lowering_prior_6mths</p>
        <p>ph_lipid_lowering_prior_1yr</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Blood pressure lowering drugs</td>
      <td colspan="1">
        <p>ph_bp_lowering_prior_6mths</p>
        <p>ph_bp_lowering_prior_1yr</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Anti-diabetes drugs</td>
      <td colspan="1">
        <p>ph_antidiabetes_prior_6mths</p>
        <p>ph_antidiabetes_prior_1yr</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Anti-anginals</td>
      <td colspan="1">
        <p>ph_antianginals_prior_5yrs_3evts</p>
        <p>
          <br/>
        </p>
      </td>
      <td colspan="1">
        <ul>
          <li>Can be used to create an improved history of angina.</li>
          <li>Only unstable angina is defined in history of CVD and is excluded</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Loop-diruetics</td>
      <td colspan="1">ph_loopdiur_prior_5yrs_3evts</td>
      <td colspan="1">
        <ul>
          <li>Used as a exclusion criteria to further remove people with a history of heart failure</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
<h3>Auxiliary Dataset</h3>
<p>A monthly index from 1-60 was created to mark each month prior to index time-point; as there are 60 months in the 5 years prior to 2012-12-31. The index value of 1 marks January 2008 and the index value of 60 marks December 2012. The aim is to obtain a sequence of between 1 and 60 that represents the monthly duration in which each feature is activated. Note: a <em>feature</em> is a distinct chemical or ICD code. Two auxillary datasets were provided to Sebastinano:</p>
<ol>
  <li>An index of all drug dispensing by chemical ID in the last 5 years</li>
  <li>An index of all admissions by ICD-10 code in the last 5 years</li>
</ol>
<p>For drug dispensing: the <em style="letter-spacing: 0.0px;">medicated duration</em> was calculated for each unique chemical using <em style="letter-spacing: 0.0px;">date dispensed</em> and <em style="letter-spacing: 0.0px;">days supply</em>. The theoretical drug coverage for each month was converted to an indexed sequence containing values between 1 and 60. This was repeated for each chemical and each individual. The resulting dataset appears as below.</p>
<p>For hospital admissions, similar process was followed. The time spent in hospital for each month was converted to an indexed sequence. This was repeated for each ICD-10 code and each individual. The resulting dataset appears below.</p>
<p>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="image2020-3-30_15-58-10.png"/>
  </ac:image>
  <ac:image ac:height="250">
    <ri:attachment ri:filename="image2020-3-30_15-57-1.png"/>
  </ac:image>
</p>
<p>
  <br/>
</p>
<p>
  <strong>Diagnosis Type</strong>
</p>
<p>Additionally, the diagnosis type has been included in version 2 of the admissions auxiliary dataset. There are four types: A = Primary diagnosis, B= Secondary diagnosis, E = External cause of injury, and O = procedure or operation. This dataset is melted quite long given that each group is now defined by patient ID, ICD code, and diagnosis type; each with a sequence of length up to 60.</p>
<h3>CVD Event Type Prioritisation</h3>
<p>
  <em>Event Priority</em>: If multiple fatal CVD sub-types occur on same date, then prioritise type using following hierarchy:</p>
<ol>
  <li>MI</li>
  <li>Unstable Angina</li>
  <li>Ischaemic Stroke</li>
  <li>Haemorrhagic Stroke</li>
  <li>Heart Failure </li>
  <li>Other CHD</li>
  <li>TIA</li>
  <li>Other CeVD</li>
  <li>PVD</li>
  <li>Other CVD releated Deaths (from Mortality Collection Only)</li>
  <li>PCI/CABG (from NMDS only in 28 days prior to death)</li>
  <li>Peripheral Procedures (from NMDS only in 28 days prior to death)</li>
</ol>
<h3>Frequently Asked Questions</h3>
<p>
  <strong>Was PHO enrolment based on new/re-enrolment in 2012 only (ie tight criterion for PHO enrolment) or new/reenrolment over the previous 3 years?</strong>
</p>
<p>This is using the original tight criteria of requiring hard-coded dates. However, this is only part-truth. In reality, I initiated the whole process by first combining ALL YEARS and ALL QUARTERS of the PHO collection which creates a large ~260M row dataset. Then I group individuals by their year of contact using two types of dates – the ‘last consult date’ and the ‘enrolment date’. From there, I was able to establish their YEAR of contact based on actual hard dates (i.e. either the last consult date or the enrolment date). So indeed this is still the “tight” criterion (as hard dates are used) but allows for the inclusion of all other quarterly datasets in the entire collection to be considered. Having said that – I am happy as to go with whichever approach you deem most fitting, as it is more important to be consistent. If there have been updates to the method, it would be good to implement for this project.</p>
<p>
  <br/>
</p>
<p class="auto-cursor-target">
  <br/>
