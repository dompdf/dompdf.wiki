<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Personnel Management v1</title>
    <style>
      .section-table {
        width: 100%;
        border-collapse: collapse;
        table-layout: fixed;
        font-family: "Times New Roman", serif;
        font-size: 10pt;
        border: 1px solid #000;
      }
      .section-table + .section-table {
        margin-top: -1px;
      }
      .section-table th,
      .section-table td {
        border: 1px solid #000;
        padding: 8px 10px;
        vertical-align: top;
      }
      .section-table .heading-cell {
        width: 160px;
        min-width: 160px;
        max-width: 160px;
        text-align: left;
        font-weight: bold;
        background: #fafafa;
        vertical-align: top;
      }
      .document-clause {
        display: flex;
        align-items: flex-start;
      }
      .document-clause + .document-clause {
        margin-top: 8px;
        padding-top: 8px;
        border-top: 1px solid #000;
      }
      .clause-header {
        flex: 0 0 auto;
      }
      .clause-number {
        font-weight: bold;
        margin-right: 6px;
      }
      .document-content {
        flex: 1;
        text-align: justify;
        line-height: 1.5;
      }
      .document-content p {
        margin: 0 0 8px 0;
      }
      .document-content p:last-child {
        margin-bottom: 0;
      }
      .document-content ul {
        margin: 4px 0 0 0;
        padding-left: 20px;
        list-style: none;
      }
      .document-content ul li {
        margin-bottom: 4px;
      }
      .document-content ul li::before {
        content: "\2014\00a0";
      }
      .document-content ul ul li::before {
        content: "\25E6\00a0";
      }
      .sub-clause {
        margin-top: 8px;
        padding-top: 8px;
        border-top: 1px solid #000;
      }
      .sub-clause .document-clause + .document-clause {
        margin-top: 6px;
        padding-top: 6px;
      }
    </style>
  </head>
  <body
    style="
      font-family: &quot;Times New Roman&quot;, serif;
      max-width: 800px;
      margin: 2rem auto;
      padding: 0 1rem;
      line-height: 1.6;
      color: #333;
    "
  >
    <div class="section section-header" data-section-id="undefined">
      <div style="width: 100%; margin-bottom: 20px">
        <table
          style="
            width: 100%;
            border-collapse: collapse;
            table-layout: fixed;
            border: 1px solid #000;
            font-family: Arial, sans-serif;
          "
        >
          <tr>
            <td
              style="
                width: 180px;
                text-align: center;
                border: 1px solid #000;
                padding: 4px 8px;
                vertical-align: middle;
              "
              rowspan="2"
            >
              <div
                style="
                  width: 80px;
                  height: 80px;
                  border: 1px dashed #ccc;
                  display: flex;
                  align-items: center;
                  justify-content: center;
                  font-size: 10px;
                  color: #999;
                  flex-shrink: 0;
                  margin: auto;
                "
              >
                [Logo]
              </div>
            </td>
            <td
              style="
                text-align: center;
                border: 1px solid #000;
                padding: 4px 8px;
                vertical-align: middle;
              "
              colspan="2"
            >
              <div
                style="
                  font-size: 20px;
                  font-weight: bold;
                  line-height: 1.2;
                  text-transform: uppercase;
                  min-height: 24px;
                "
              >
                STANDING GROUP CIVIL<br />LABORATORY
              </div>
            </td>
            <td
              style="
                width: 150px;
                border: 1px solid #000;
                padding: 4px 8px;
                vertical-align: middle;
              "
              rowspan="2"
            >
              <div style="font-size: 16px; font-weight: bold">Doc no.:</div>
              <div
                style="
                  font-size: 16px;
                  font-weight: bold;
                  margin-top: 18px;
                  min-height: 24px;
                "
              >
                DOC-0088
              </div>
            </td>
          </tr>
          <tr>
            <td
              style="
                width: 50%;
                border: 1px solid #000;
                padding: 4px 8px;
                vertical-align: middle;
              "
            >
              <div style="font-size: 16px; font-weight: bold">TITLE:</div>
              <div
                style="
                  font-size: 18px;
                  font-weight: bold;
                  margin-top: 2px;
                  min-height: 22px;
                "
              >
                Personnel Management v1
              </div>
            </td>
            <td
              style="
                width: 140px;
                border: 1px solid #000;
                padding: 4px 8px;
                vertical-align: middle;
              "
            >
              <div style="font-size: 16px; font-weight: bold">
                Revision no.:
              </div>
              <div style="font-size: 18px; font-weight: bold; min-height: 22px">
                1
              </div>
              <div style="font-size: 11px; margin-top: 4px">[Date]</div>
            </td>
          </tr>
          <tr>
            <td
              colspan="4"
              style="
                text-align: center;
                font-size: 11px;
                padding: 2px 8px;
                line-height: 1.1;
                border: 1px solid #000;
                min-height: 16px;
              "
            >
              Unit 64, Travallyn Industrial Park, Cnr River Road & Hyskraan
              Close, Kya Sands, 2163
            </td>
          </tr>
        </table>
      </div>
    </div>
    <div class="section section-approval" data-section-id="undefined">
      <div style="margin: 20px 0">
        <table
          style="
            width: 100%;
            border-collapse: collapse;
            table-layout: fixed;
            border: 1px solid #000;
            font-family: Arial, sans-serif;
            font-size: 10pt;
          "
        >
          <thead>
            <tr>
              <th
                style="
                  border: 1px solid #000;
                  padding: 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-weight: bold;
                  font-size: 11pt;
                  text-transform: uppercase;
                  letter-spacing: 0.5px;
                  border-bottom: none;
                "
              ></th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-weight: bold;
                  font-size: 11pt;
                  text-transform: uppercase;
                  letter-spacing: 0.5px;
                "
              >
                Prepared By
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-weight: bold;
                  font-size: 11pt;
                  text-transform: uppercase;
                  letter-spacing: 0.5px;
                "
              >
                Reviewed By
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-weight: bold;
                  font-size: 11pt;
                  text-transform: uppercase;
                  letter-spacing: 0.5px;
                "
              >
                Approved By
              </th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <th
                style="
                  width: 18%;
                  border: 1px solid #000;
                  padding: 6px 8px;
                  text-align: left;
                  font-weight: bold;
                  background: #fafafa;
                  font-size: 10pt;
                "
              >
                Name
              </th>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
            </tr>
            <tr>
              <th
                style="
                  width: 18%;
                  border: 1px solid #000;
                  padding: 6px 8px;
                  text-align: left;
                  font-weight: bold;
                  background: #fafafa;
                  font-size: 10pt;
                "
              >
                Designation
              </th>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
            </tr>
            <tr>
              <th
                style="
                  width: 18%;
                  border: 1px solid #000;
                  padding: 6px 8px;
                  text-align: left;
                  font-weight: bold;
                  background: #fafafa;
                  font-size: 10pt;
                "
              >
                Date
              </th>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
            </tr>
            <tr>
              <th
                style="
                  width: 18%;
                  border: 1px solid #000;
                  padding: 6px 8px;
                  text-align: left;
                  font-weight: bold;
                  background: #fafafa;
                  font-size: 10pt;
                "
              >
                Signature
              </th>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 60px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 60px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 60px;
                "
              ></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
    <div class="section section-review_history" data-section-id="undefined">
      <div style="margin: 20px 0">
        <table
          style="
            width: 100%;
            border-collapse: collapse;
            table-layout: fixed;
            border: 1px solid #000;
            font-family: Arial, sans-serif;
            font-size: 10pt;
          "
        >
          <thead>
            <tr>
              <th
                colspan="4"
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #b5b5b5;
                  text-align: center;
                  font-size: 18pt;
                  font-weight: bold;
                  letter-spacing: 0.5px;
                  color: #000;
                "
              >
                REVIEW HISTORY
              </th>
            </tr>
            <tr>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #f5f5f5;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                Date of Review
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #f5f5f5;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                Reviewed By
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #f5f5f5;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                Signature
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #f5f5f5;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                Date of Next Review
              </th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
    <div class="section section-revision_history" data-section-id="undefined">
      <p style="color: #999">[Revision history will appear here]</p>
    </div>
    <div class="section section-knowledge" data-section-id="undefined">
      <table class="section-table">
        <tr>
          <th
            class="heading-cell"
            rowspan="2"
            style="width: 160px; max-width: 160px; min-width: 160px"
          >
            1.0<br />
            PURPOSE
          </th>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">1.1.</span>
              </header>
              <div class="document-content">
                All personnel performing laboratory activities (full-time and or
                contracted) having influence on outcomes are to act impartially,
                be competent and work according to established and documented
                management system documentation. Consistency is a prerequisite;
                thus, for all to perform assigned laboratory activities,
                management has designed and documented competence requirements
                for each function influencing the results of lab activities
                undertaken — these includes education, qualification, training,
                technical knowledge, skills and experience.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">1.2.</span>
              </header>
              <div class="document-content">
                <p>
                  The procedure defines the process undertaken to ensure all
                  assigned duties/activities are performed by competent &amp;
                  authorized personnel. Management regards all employees as its
                  greatest asset. The procedure defines how personnel are
                  assessed for competencies
                </p>
                <p>
                  <strong><u>after </u></strong>
                </p>
                <p>
                  being trained; related to assigned duties appropriate to
                  education, training, skills and experience. Specific personnel
                  are authorized to perform specific tasks according to the
                  educational background and experience. Records of all training
                  activities are kept in each employee's file.
                </p>
              </div>
            </article>
          </td>
        </tr>
      </table>
      <table class="section-table">
        <tr>
          <th
            class="heading-cell"
            rowspan="4"
            style="width: 160px; max-width: 160px; min-width: 160px"
          >
            2.0<br />
            SCOPE
          </th>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">2.1.</span>
              </header>
              <div class="document-content">
                This document applies to on-the-job training, in-house trainings
                for existing and new employee. The training received is in
                accordance with defined requirements /activities performed in
                the laboratory as documented in job descriptions which may
                include amongst others verification and authorization of
                personnel to operate specific equipment, perform test, evaluate
                result and sign test report.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">2.2.</span>
              </header>
              <div class="document-content">
                Scope also covers training facilitation for existing employees
                identified through identification of deficiencies/ lack of
                required competencies in various activities performed in the
                laboratory and as determined by management.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">2.3.</span>
              </header>
              <div class="document-content">
                The training procedure is applicable to all employees, for the
                introduction of new procedures and methods, for retraining of
                employees, and for re-verification of employee performance.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">2.4.</span>
              </header>
              <div class="document-content"></div>
            </article>
          </td>
        </tr>
      </table>
      <table class="section-table">
        <tr>
          <th
            class="heading-cell"
            rowspan="1"
            style="width: 160px; max-width: 160px; min-width: 160px"
          >
            3.0<br />
            ABBREVIATIONS
          </th>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">3.1.</span>
              </header>
              <div class="document-content">
                <p>MS:</p>
                <p>LM-Laboratory&nbsp;Manager</p>
                <p>QC-Quality&nbsp;Control</p>
                <p>NC-Nonconformity</p>
                <p>STD:</p>
                <p>SANAS:</p>
                <p>NC:</p>
                <p>QC-Quality&nbsp;Control</p>
              </div>
            </article>
          </td>
        </tr>
      </table>
      <table class="section-table">
        <tr>
          <th
            class="heading-cell"
            rowspan="8"
            style="width: 160px; max-width: 160px; min-width: 160px"
          >
            4.0<br />
            TERMS AND DEFINITIONS
          </th>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">4.1.</span>
              </header>
              <div class="document-content">
                Nonconformance: The non-fulfillment of specified requirements.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">4.2.</span>
              </header>
              <div class="document-content">
                Standard Operating Procedure (SOP): A Laboratory guideline
                describing procedures and steps in performing specific duties.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">4.3.</span>
              </header>
              <div class="document-content">
                Training: process to provide and develop knowledge, skills and
                behaviors to meet requirements.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">4.4.</span>
              </header>
              <div class="document-content">
                Competence: demonstrated application of skills and knowledge.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">4.5.</span>
              </header>
              <div class="document-content">
                Process: set of interrelated or interacting activities which
                transform inputs into outputs.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">4.6.</span>
              </header>
              <div class="document-content">
                Procedure: a specified way to carry out an activity of a
                process.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">4.7.</span>
              </header>
              <div class="document-content">
                Qualification: The personnel are required to receive some kind
                of a qualification to be able to perform particular job, thus
                education is required.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">4.8.</span>
              </header>
              <div class="document-content">
                Education is received from academic institution, where a
                particular knowledge is gained then a qualification is
                conferred.
              </div>
            </article>
          </td>
        </tr>
      </table>
      <table class="section-table">
        <tr>
          <th
            class="heading-cell"
            rowspan="7"
            style="width: 160px; max-width: 160px; min-width: 160px"
          >
            5.0<br />
            PROCEDURE
          </th>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">5.1.</span>
              </header>
              <div class="document-content">
                Training Before starting assigned duties, the employee should be
                familiar with all work-related documents. These documents
                include procedures, work instructions, applicable manuals, and
                regulations. Training requirements are outlined and documented
                based on the job description of duties. New employees should
                complete all trainings meant for new employees before starting
                work. The level of training is determined by the employee's
                educational qualifications, experience, complexity of the
                procedure, and prior knowledge of the activity/ method
                performed. The employee will not perform any procedure, or
                method until all applicable training has been completed and
                competency demonstrated. Employees undergoing training are
                supervised until training is completed and competency
                demonstrated. Staff members may request training related to
                their job. Upon completion of training submit documentation to
                the LM/QM for filing.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause sub-clause">
              <header class="clause-header">
                <span class="clause-number">5.1.1.</span>
              </header>
              <div class="document-content">
                Training Techniques The training process for technical
                procedures such as laboratory testing consists of the following
                steps: Trainee reads the laboratory procedures, work
                instructions, manufacturer's manuals or other applicable
                documents. Skilled or competent person or a vendor can
                facilitate training or demonstrate an activity where a trainee
                needs to observe. Trainee performs the procedure under
                observation by a trainer. Trainee successfully completes the
                procedure. Documentation of these tasks are to be captured/
                recorded and be submitted for filing in the employee's training
                file.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause sub-clause">
              <header class="clause-header">
                <span class="clause-number">5.1.2.</span>
              </header>
              <div class="document-content">
                Training process for non-technical procedures Reading laboratory
                procedures and Instructions, Demonstrations by competent
                personnel, Lectures and discussions, Self-study, Computer-based
                training, Documentation of these tasks is submitted for filing
                in the employee's training file.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">5.2.</span>
              </header>
              <div class="document-content">
                Competence assessment The effectiveness of training is evaluated
                by but not limited to reviews performed by management and
                performance evaluations.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause sub-clause">
              <header class="clause-header">
                <span class="clause-number">5.2.1.</span>
              </header>
              <div class="document-content">
                Assessment tools include the following: Administration of a
                written evaluation: written evaluations can be used in areas
                where verification of a participant's knowledge is desired.
                Knowledge of theory or principles, problem-solving ability,
                logical sequence used, and independent or group decision making
                may be ascertained. Observation of procedure, process, or
                outcome: observation by a trainer of an employee performing or
                demonstrating a procedure. Verification of response to
                situational problems or calculations related to the procedure:
                example circumstances include resolution of a posed and
                procedure-related situational problem or recommendation of
                procedure-related course of action that is consistent with
                policies and regulations. Response to oral queries related to a
                step or procedure: answers provided by the employee to questions
                asked by trainer. Testing blind QC samples: employees are
                unaware when blind test samples are assigned. They appear
                identical to other samples, are in routinely used containers,
                and are from a similar source. The intent is to provide
                simulated samples to measure realistic analytic conditions. This
                tool assesses all phases of laboratory performance.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause sub-clause">
              <header class="clause-header">
                <span class="clause-number">5.2.2.</span>
              </header>
              <div class="document-content">
                Documentation of Training Verification includes: Completion of
                training checklists prepared internally for all procedures that
                an employee performs. Completion of the procedure with
                submission of written evidence. Completion of blinded QC
                samples, PT/ILC surveys, QC samples, and duplicate testing with
                submission of results that are within acceptable criteria
                limits. Completion of written evaluations, signing
                acknowledgment of reading assigned work instructions. Attendance
                sign-in sheets on in-house training, certificates from
                manufacturer's training courses. Completed paperwork on safety
                training and orientation. Staff members will be retrained
                whenever significant changes occur in policies, values, goals,
                procedures, processes, and methods or instruments. Staff members
                will be retrained when the level of performance is
                unsatisfactory as shown by any of the assessment tools. Job
                requirements, internal audit reports, and corrective action
                activities determine employee-training needs. In addition,
                annual reviews are conducted with each staff member, at which
                time the employee's training needs, as well as the effectiveness
                of the previous training is discussed. Each staff is made aware
                of the relevance and importance of their activities and how they
                contribute to the achievement of the quality objectives. Where
                personnel certification is required, either by regulatory
                standards or by the client, the specified personnel
                certification requirements are fulfilled appropriately. Staff
                members responsible for opinions and interpretations included in
                test reports must have; in addition to the appropriate
                qualifications, training, skills, experience, and satisfactory
                knowledge of the testing carried out, the following: Relevant
                knowledge of the technology used for the tests, or the way they
                are used or intended to be used. Knowledge of the general
                requirements expressed in the regulations and STDs. An
                understanding of the significance of deviations found regarding
                the normal use of the results concerned.
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">5.3.</span>
              </header>
              <div class="document-content">
                Laboratory maintains current job descriptions for managerial,
                technical, and key support personnel involved in laboratory
                operations. Job descriptions, at minimum, include the following:
                Responsibilities for executing assigned tasks include:
                Responsibilities with respect to the planning of tests and
                review of test methods. Development, modification, verification,
                and validation of methods. Report, review, or evaluation of test
                results to ensure validity then authorization. Responsibilities
                for reporting opinions and interpretations. Responsibilities
                with respect to method modification and development and
                verification of new methods. Expertise and experience required.
              </div>
            </article>
          </td>
        </tr>
      </table>
      <table class="section-table">
        <tr>
          <th
            class="heading-cell"
            rowspan="1"
            style="width: 160px; max-width: 160px; min-width: 160px"
          >
            6.0<br />
            REFERENCES
          </th>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">6.1.</span>
              </header>
              <div class="document-content">
                ISO/IEC 17025:2005 (E), General requirements for the competence
                of testing and calibration laboratories.
              </div>
            </article>
          </td>
        </tr>
      </table>
      <table class="section-table">
        <tr>
          <th
            class="heading-cell"
            rowspan="3"
            style="width: 160px; max-width: 160px; min-width: 160px"
          >
            7.0<br />
            RELATED DOCUMENTS
          </th>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">7.1.</span>
              </header>
              <div class="document-content">
                Personnel File with required records
              </div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">7.2.</span>
              </header>
              <div class="document-content">Training Log</div>
            </article>
          </td>
        </tr>
        <tr>
          <td style="width: auto">
            <article class="document-clause">
              <header class="clause-header">
                <span class="clause-number">7.3.</span>
              </header>
              <div class="document-content">Competence Evaluation Reports</div>
            </article>
          </td>
        </tr>
      </table>
    </div>
    <div class="section section-acknowledgement" data-section-id="undefined">
      <div style="margin: 20px 0">
        <div
          style="
            font-size: 16pt;
            font-weight: bold;
            text-align: center;
            margin-bottom: 4px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
          "
        >
          SOP Acknowledgement of Reading - Sign-off Sheet
        </div>
        <div
          style="
            font-size: 10pt;
            text-align: center;
            margin-bottom: 12px;
            font-style: italic;
            color: #555;
          "
        >
          By signing this form, I hereby acknowledge that I have read and
          understood the above contents
        </div>
        <table
          style="
            width: 100%;
            border-collapse: collapse;
            table-layout: fixed;
            border: 1px solid #000;
            font-family: Arial, sans-serif;
            font-size: 10pt;
          "
        >
          <thead>
            <tr>
              <th
                style="
                  border: 1px solid #000;
                  padding: 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-weight: bold;
                  font-size: 11pt;
                  text-transform: uppercase;
                  letter-spacing: 0.5px;
                "
              >
                S/No.
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-weight: bold;
                  font-size: 11pt;
                  text-transform: uppercase;
                  letter-spacing: 0.5px;
                "
              >
                NAME OF STAFF
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-weight: bold;
                  font-size: 11pt;
                  text-transform: uppercase;
                  letter-spacing: 0.5px;
                "
              >
                SIGNATURE
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-weight: bold;
                  font-size: 11pt;
                  text-transform: uppercase;
                  letter-spacing: 0.5px;
                "
              >
                DATE
              </th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                  width: 8%;
                  text-align: center;
                "
              >
                <span style="color: #999">1</span>
              </td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                  width: 8%;
                  text-align: center;
                "
              >
                <span style="color: #999">2</span>
              </td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                  width: 8%;
                  text-align: center;
                "
              >
                <span style="color: #999">3</span>
              </td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                  width: 8%;
                  text-align: center;
                "
              >
                <span style="color: #999">4</span>
              </td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                  width: 8%;
                  text-align: center;
                "
              >
                <span style="color: #999">5</span>
              </td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                  width: 8%;
                  text-align: center;
                "
              >
                <span style="color: #999">6</span>
              </td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  vertical-align: middle;
                  height: 34px;
                "
              ></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
    <div class="section section-amendment_history" data-section-id="undefined">
      <div style="margin: 20px 0">
        <table
          style="
            width: 100%;
            border-collapse: collapse;
            table-layout: fixed;
            border: 1px solid #000;
            font-family: Arial, sans-serif;
            font-size: 10pt;
          "
        >
          <thead>
            <tr>
              <th
                colspan="6"
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #b5b5b5;
                  text-align: center;
                  font-size: 18pt;
                  font-weight: bold;
                  letter-spacing: 0.5px;
                  color: #000;
                "
              >
                AMENDMENT HISTORY
              </th>
            </tr>
            <tr>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                S/N
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                Previous
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                Changes made
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                Approval
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                Date reviewed
              </th>
              <th
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  background: #d9d9d9;
                  text-align: center;
                  font-size: 11pt;
                  font-weight: bold;
                "
              >
                Signature
              </th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
            <tr>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
              <td
                style="
                  border: 1px solid #000;
                  padding: 6px 8px;
                  height: 34px;
                  vertical-align: middle;
                "
              ></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
    <div class="section section-footer" data-section-id="undefined">
      <table
        style="
          width: 100%;
          border-collapse: collapse;
          font-family: &quot;Times New Roman&quot;, serif;
          font-size: 10pt;
          border: 1px solid #000;
          margin-top: 20px;
        "
      >
        <tr>
          <td
            style="
              width: 28%;
              border: 1px solid #000;
              padding: 2px 6px;
              font-style: italic;
            "
          >
            Effective Date: [Date]
          </td>
          <td
            style="
              width: 44%;
              border: 1px solid #000;
              text-align: center;
              padding: 2px 6px;
            "
          >
            <span style="color: #c00000; font-weight: bold; font-style: italic"
              >CONTROLLED DOCUMENT</span
            >
          </td>
          <td
            style="
              width: 28%;
              border: 1px solid #000;
              text-align: right;
              padding: 2px 6px;
              font-style: italic;
            "
          >
            Page {page} of {total}
          </td>
        </tr>
      </table>
    </div>
  </body>
</html>
