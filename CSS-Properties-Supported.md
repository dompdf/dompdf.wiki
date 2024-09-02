<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap');
.poppins-regular {
  font-family: "Poppins", sans-serif;
  font-weight: 400;
  font-style: normal;
}

.poppins-medium {
  font-family: "Poppins", sans-serif;
  font-weight: 500;
  font-style: normal;
}

.poppins-semibold {
  font-family: "Poppins", sans-serif;
  font-weight: 600;
  font-style: normal;
}

.poppins-bold {
  font-family: "Poppins", sans-serif;
  font-weight: 700;
  font-style: normal;
}

:root{
  --font-color: black;
  --highlight-color: #10498a;
  --header-bg-color: #B8E6F1;
  --table-row-separator-color: #BFC0C3;
}

@page{
  size:A4;

  @top-left{
  	content:element(header);
  }
}
body {
    margin: 0;
    padding: 0cm;
    color: var(--font-color);
    font-family: "Poppins", sans-serif;
    font-size: 10pt;
    letter-spacing: 0.3px;
}
a{
  color:#cccccc;
  text-decoration:none;
}
header{
  /* height:8cm;
  padding:0 2cm; */
  position:running(header);
  background-color: #10498a;
    background-position: center;
    background-size: cover;
    -webkit-print-color-adjust: exact;
    border-radius: 20px 20px 0px 0px;
}
header .headerSection {
    display: flex;
    justify-content: space-between;
    padding: 15px 20px;
    align-items: center;
    -webkit-print-color-adjust: exact;
}

.bottom-section {
    padding: 15px 20px;
    background: #10498a;
    border-radius: 0px 0px 20px 20px;
    -webkit-print-color-adjust: exact;
}
header .headerSection:last-child {
    padding-bottom: 10px;
    display: flex;
    align-items: center;
    /* background: #10498a; */
    padding: 15px 20px;
    border-radius: 0px;
    background-size: cover;
    background-position: center;
    -webkit-print-color-adjust: exact; 
    border-top: 1px solid #ffffff;
}
.logo-img {
    border: 1px solid #b3cbe7;
    background: #fff;
    padding: 5px;
    border-radius: 5px;
}
.user-profile {
    border: 2px solid #ffffff;
    border-radius: 3px;
    overflow: hidden;
    background: #00a0e3;
    -webkit-print-color-adjust: exact;
}
header .headerSection div:last-child{
  width: 80%;
padding-left: 20px;
}
header .logoAndName{
  display:flex;
  align-items:center;
  justify-content:space-between;
}
header .logoAndName svg{
  width:1.5cm;
  height:1.5cm;
  margin-right:.5cm;
}
header .headerSection h3{
  margin:0 .75cm 0 0;
color: #fff;
}
header .headerSection div:last-of-type h3:last-of-type{
  margin-bottom: 4px;
  font-weight: 600;
}
header .headerSection div p{
  margin-bottom: 4px;
  line-height: normal;
  color: #fff;
}
header h1,
header h2,
header h3,
header p{
  margin:0;
}
header .logoDetails {
  text-align:right;
  font-size:1em;
  text-transform:none;
}
main {
    padding: 25px 15px;
    border-left: 1px solid #e4eef9;
    border-right: 1px solid #e4eef9;
}
.h1-heading {
  color: var(--highlight-color);
    font-size: 20px;
    font-weight: 500;
    margin: 0;
    margin-bottom: 0px;
}
p {
    font-size: 14px;
    color: #111;
    font-weight: 400;
    margin: 0px;
    text-align: justify;
}
.data-list h2 {
  margin: 15px 0px 5px 0px;
    font-weight: 500;
    font-size: 18px;
    color: var(--highlight-color);
}
ul.ul-list {
  padding: 0px;
    margin: 0;
    display: flex;
    flex-wrap: wrap;
}
ul.ul-list li.li-list {
    list-style: none;
    font-size: 14px;
    color: #111;
    font-weight: 400;
    text-align: justify;
    background: #fff;
    border-bottom: 1px solid #e4eef9;
    margin: 10px 16px;
    position: relative;
    display: flex;
    align-items: flex-start;
    padding-bottom: 10px;
    width: calc(100%/2 - 32px);
    -webkit-print-color-adjust: exact;
}

ul.ul-list li.li-list .list-details {
  margin-left: 15px;
}
ul.ul-list li.li-list .list-img span {
  min-width: 30px;
    border-radius: 100%;
    color: #fff;
    display: block;
    height: 30px;
    line-height: 30px;
    text-align: center;
    font-weight: 500;
}

ul.ul-list li.li-list:nth-child(n+1) .list-img span {
    background: rgb(105 4 152);
        -webkit-print-color-adjust: exact;
}
ul.ul-list li.li-list:nth-child(n+2) .list-img span {
    background: rgb(44 178 179);
        -webkit-print-color-adjust: exact;
}
ul.ul-list li.li-list:nth-child(n+3) .list-img span {
    background: #00a0e3;
        -webkit-print-color-adjust: exact;
}
ul.ul-list li.li-list:nth-child(n+4) .list-img span {
    background: rgb(165 187 0);
        -webkit-print-color-adjust: exact;
}
ul.ul-list li.li-list:nth-child(n+1) .list-details strong {
  color: rgb(105 4 152);
}
ul.ul-list li.li-list:nth-child(n+2) .list-details strong {
  color: rgb(44 178 179);
}
ul.ul-list li.li-list:nth-child(n+3) .list-details strong {
  color: #00a0e3;
}
ul.ul-list li.li-list:nth-child(n+4) .list-details strong {
  color: rgb(165 187 0);
}
ul.ul-list li.li-list:nth-child(n+3), ul.ul-list li.li-list:nth-child(n+4) {
  border-bottom: none;
  padding-bottom: 0px;
  margin-bottom: 0px;
}
ul.ul-list li.li-list strong {
  font-weight: 500;
  display: block;
  text-align: left;
}

.data-list.list2 p {
  margin-bottom: 10px;
}
.social-inline {
  margin-top: 5px;
}
.social-inline a {
  display: flex;
  color: #f7f7f7;
}
.social-inline img {
  width: 16px;
  margin-right: 10px;
}
</style>
<header style="background-image: url(images/counter-bg.png);">
  <div class="headerSection">
    <div class="logoAndName">
      <img src="images/square_full_logo.svg" class="logo-img" height="60px">
    </div>
    <div class="logoDetails">
      <img src="images/Square_ab_sab_kuch_aasan.jpg" class="logo-img" height="60px">
    </div>
  </div>
  <div class="headerSection" >
    <div class="user-profile">
      <img src="images/profile-photo.jpg" width="100px">
    </div>
    <div>
      <p>Meet Your Insurance Advisor
      </p>
      <h3>Mr. Anand Bansal</h3>
      <p>9999999999
      </p>
      <p>xxxxxxxxx@gmail.com
      </p>
      <p>SIBPOSXXXX
      </p>
    </div>
  </div>
</header>
<main>

  <div class="data">
    <h1 class="h1-heading">Dear Mr Alok Kumar</h1>
    <p>Welcome to Square Insurance. Our mission is to provide comprehensive, tailored insurance solutions that protect your future and offer peace of mind. With over 13 years of excellence and a commitment to customer satisfaction, we strive to be your trusted partner in navigating life's uncertainties. We are proud to have sold more than 10 lakh policies, reflecting our dedication to serving our clients.</p>
  </div>
<div class="data-list" style="margin-top: 20px;">
  <h2>Our Services</h2>
  <ul class="ul-list">
    <li class="li-list">
      <div class="list-img">
        <span>1</span>
      </div>
    <div class="list-details"><strong>Health Insurance</strong>Comprehensive health insurance coverage & personal accidental policies tailored to meet your medical needs.</div></li>
    <li class="li-list">
      <div class="list-img">
        <span>2</span>
      </div>
      <div class="list-details">
      <strong>Life Insurance & Retirement Planning</strong>Secure your family’s future with our life insurance policies. Plan your retirement with our expert guidance and financial products.
    </div></li>
    <li class="li-list">
      <div class="list-img">
        <span>3</span>
      </div>
      <div class="list-details">
      <strong>Business Insurance</strong>Protect your business assets and operations with our specialized policies.
    </div></li>
    <li class="li-list">
      <div class="list-img">
        <span>4</span>
      </div>
      <div class="list-details">
      <strong>Personal Insurance</strong>Customized plans to protect your Motor, Bike, Home, other vehicles, and personal belongings.
    </div></li>
  </ul>
</div>
<div class="data-list list2">
  <h2>You’re Peace of Mind, Our Priority</h2>
  <p>At Square Insurance Brokers, we believe in proactive protection. We equip you with the right plan and safeguard it with policies covering motor, health, life, personal accident, travel, fire, and more, ensuring you are prepared for any surprises life may bring.</p>
  <p style="margin-bottom: 0px;">Thank you for choosing us as your trusted insurance partner. We look forward to serving you and helping you achieve financial security and peace of mind.</p>
</div>

</main>
<div class="data-list bottom-section">
  <p style="color: #fff; font-size: 16px;"><strong style="font-weight: 500;">Regards</strong></p>
  <p style="color: #fff;">Square Insurance Brokers</p>
  <p class="social-inline"><a href="https://www.squareinsurance.in/"  target="_blank"><img src="images/web.svg"/>www.squareinsurance.in</a></p>
  <p class="social-inline"><a href="mailto:info@squareinsurance.in"  target="_blank"><img src="images/email.svg"/>info@squareinsurance.in</a></p>
</div>

