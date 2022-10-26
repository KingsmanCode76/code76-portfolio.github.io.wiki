`header {
    background-color: lightgrey;
    color: blue;
    display: flex;
    flex-direction: row;
    justify-content: space-between;
}

footer {
    background-color: lightgrey;
    color: blue;
    width: 100%;
    height: 100%;
    margin-top: 100%;
    background-image: url(IMAGES/FUTER-VID.mp4);
    background-size: 100%;
}

/* HEX_PLACE -2:34 */
 


.header-logo {
    font-size: 1.5cm;
    font-family: Algerian, Arial Black, Helvetica, sans-serif;
    color: red;
    
}

.header-logo a{
    text-decoration: none;
}

.footer-logo {
    display:flex;
    flex-direction: row;
    align-items: start;
    font-size: 1.5cm;
    font-family: Algerian, Arial Black, Helvetica, sans-serif;
    color:red;
}

.footer-logo a{
    text-decoration: none;
}

.nav-menu ul {
    display: flex;
    flex-direction: row;
    
}

.nav-menu ul li{
    list-style-type: none;
    padding-left: 0.2cm;
    padding-right: 0.2cm;
}

.nav-menu ul li a{
    text-decoration: none;
}

.footer-items {
    display: flex;
    flex-direction: column;
}

.footer-pages-list {
    list-style-type: none;
    text-decoration : none;
    display: flex;
    flex-direction : row;
    align-items: start;
    margin-right: 20%;
}

.footer-pages-list ul {
    text-decoration : none;
    list-style-type: none;
    margin-right: 30%;

}

.footer-pages-list ul li {
    text-decoration : none;
    list-style-type: none;
    margin-right: 40%;
}

.contact-info{
    list-style-type: none;
    display: flex;
    flex-direction: column;
    align-items: end;
}



.contact-info ul{
    list-style-type: none;
}

.contact-info a{
    text-decoration: none;
}

.social-medias {
    display: flex;
    flex-direction: row;
    justify-content: center;
}

.social-medias ul {
    list-style-type: none;
    display: flex;
    flex-direction: row;    
}

.social-medias ul li{
    list-style-type: none;
    padding-left: 0.2cm;
    padding-right: 0.2cm;
}

.social-medias ul li a{
    display: flex;
    justify-content: center;
    text-decoration: none;
    text-align: center;    
}

.services-p{
    justify-content: center;
    align-items: center;
    /*margin-left: 20%*/
    text-align: center;
}

.copyright-mark {
    display: flex;
    flex-direction: row;
    /*padding-left: 50%;
    padding-right: 50%;*/
    justify-content: center;
}

.copyright-mark a{
    text-decoration: none;
}

body {
    /*background: rgb(45,35,210);
    background: linear-gradient(90deg, rgba(45,35,210,1) 2%, rgba(68,212,42,1) 42%, rgba(213,15,49,0.9920343137254902) 96%);
    */
    background: rgb(34,195,63);
    background: linear-gradient(48deg, rgba(34,195,63,1) 40%, rgba(45,108,253,1) 100%);
}


.title-h{
    font-size: 0.4cm;
    font-family: Algerian, Arial Black, Helvetica;
    color: blue;
    text-align:center;
}

.title-p{
    font-size: 0.5cm;
    font-family: Arial Black, Helvetica;
    color: blue;
    text-align:center;
}

.boxes-HP {
    display: flex;
    align-items: center;
    margin-top: 2%;
    /*justify-content: space-between;*/
    margin-right: 5%;
    margin-left: 5%;
    padding: 1cm;
    z-index: 1;
}



.par1 {
    margin-right: 1cm;
    border: 0.05cm solid white;
    border-radius: 2cm;
    border-right: 2cm;
    border-top-left-radius: 0.4cm;
    border-top-right-radius: 0.4cm;
    border-bottom-left-radius: 0.4cm;
    border-bottom-right-radius: 0.4cm;
    /* this lines down is used to up bring,
     the border upwards and create cool shadow*/
    box-shadow: 20px 20px 50px rgba(0, 0, 0, 1);
    background: rgba(225, 225, 225, 0.5);
    background-color: none;
    overflow: hidden;
}


.par2 {
    margin-right: 1cm;
    border: 0.05cm solid white;
    border-radius: 2cm;
    border-right: 2cm;
    border-top-left-radius: 0.4cm;
    border-top-right-radius: 0.4cm;
    border-bottom-left-radius: 0.4cm;
    border-bottom-right-radius: 0.4cm;
    /* this lines down is used to up bring,
     the border upwards and create cool shadow*/
    box-shadow: 20px 20px 50px rgba(0, 0, 0, 1);
    background: rgba(225, 225, 225, 0.5);
    background-color: none;
    overflow: hidden;
}


.par3 {
    border: 0.05cm solid white;
    border-radius: 2cm;
    border-right: 2cm;
    border-top-left-radius: 0.4cm;
    border-top-right-radius: 0.4cm;
    border-bottom-left-radius: 0.4cm;
    border-bottom-right-radius: 0.4cm;
    /* this lines down is used to up bring,
     the border upwards and create cool shadow*/
    box-shadow: 20px 20px 50px rgba(0, 0, 0, 1);
    background: rgba(225, 225, 225, 0.5);
    background-color: none;
    overflow: hidden;
}

.parH p {
    color: white;
    font-size: 0.4cm;
    font-family: Helvetica, Arial white, Helvetica;
    background-image: url(IMAGES/bgimg.jpg);
    background-size: 100%;
    z-index: 2;
}

/* STYLING THE CONTACT FORM 
 WITH BORDERS,
 THE BORDERS ARE IN RADIUS MODE

*/
.style-form{
    display: flex;
    flex-direction: column;
    margin-top: 10%;
    margin-left: 2%;
    margin-right: 0.2%;

    padding-top: 2%;
    padding-bottom: 0.0000001%;

    padding-left: 2%;
    padding-right: 2%;

    border: 0.1cm solid red;
    border-radius: 1cm;
    /*border-right: 0.05cm;
    border-left: 0.05cm;*/
    border-top-left-radius: 0.8cm;
    border-top-right-radius: 0.8cm;
    border-bottom-left-radius: 0.8cm;
    border-bottom-right-radius: 0.8cm;
}




.cont-form {
    display: flex;
    flex-direction: row;
}

/* ITEMS INSIDE THE FORMS */
/*THE INPUT SECTIONS */
input {
    width: 50%;
}

/*THE TEXT AREA SECTION */
textarea {
    width: 70%;
    height: 3cm;
}

/* THE COMBOBOX OPTIONS */
select option {
    color: green;
    background-color: white;
}

select option:on-hover {
    color: black;
    background-color: white;
}

/*THE BUTTONS SECTIONS */
button{
    /*margin-left: 6%;
    width:5cm;
    padding-left: 2%;
    padding-right: 2%;*/
    width: 60%;
    height: 0.5cm;
    height: 1cm;
    background-color: blue;
    color: white;
    
    border: 0.1cm solid blue;
    border-radius: 1cm;
    /*border-right: 0.05cm;
    border-left: 0.05cm;*/
    border-top-left-radius: 1cm;
    border-top-right-radius: 1cm;
    border-bottom-left-radius: 1cm;
    border-bottom-right-radius: 1cm;
}

button:hover{
    background-color: lightgreen;
    color: black;
}

button:on-click {
    background-color: green;
    color: #333;
}
/*
.slider-frame{
    overflow: hidden;
    height: 800px;
    width: 1200px;
    margin-left: 360px;
    margin top: 20px;
}
*/

.mySlides {
    margin-top: 20%;
    width: 15cm;
    height:14cm;
    position: relative;
    float: left;
}



#slider {
  height: 35vw;
  position: relative;
  perspective: 1500px;
  transform-style: preserve-3d;
}



#slider label {
  margin: auto;
  width: 60%;
  height: 100%;
  border-radius: 4px;
  position: absolute;
  left: 0; right: 0;
  cursor: pointer;
  transition: transform 0.4s ease;
}




/*
#slider img {
  margin: auto;
  width: 60%;
  height: 100%;
  border-radius: 4px;
  position: absolute;
  left: 0; right: 0;
  cursor: pointer;
  transition: transform 0.4s ease;
}
*/

#s1:checked ~ #slide4, #s2:checked ~ #slide5,
#s3:checked ~ #slide1, #s4:checked ~ #slide2,
#s5:checked ~ #slide3 {
  box-shadow: 0 1px 4px 0 rgba(0,0,0,.37);
  transform: translate3d(-30%,0,-200px);
}

#s1:checked ~ #slide5, #s2:checked ~ #slide1,
#s3:checked ~ #slide2, #s4:checked ~ #slide3,
#s5:checked ~ #slide4 {
  box-shadow: 0 6px 10px 0 rgba(0,0,0,.3), 0 2px 2px 0 rgba(0,0,0,.2);
  transform: translate3d(-15%,0,-100px);
}

#s1:checked ~ #slide1, #s2:checked ~ #slide2,
#s3:checked ~ #slide3, #s4:checked ~ #slide4,
#s5:checked ~ #slide5 {
  box-shadow: 0 13px 25px 0 rgba(0,0,0,.3), 0 11px 7px 0 rgba(0,0,0,.19);
  transform: translate3d(0,0,0);
}

#s1:checked ~ #slide2, #s2:checked ~ #slide3,
#s3:checked ~ #slide4, #s4:checked ~ #slide5,
#s5:checked ~ #slide1 {
  box-shadow: 0 6px 10px 0 rgba(0,0,0,.3), 0 2px 2px 0 rgba(0,0,0,.2);
  transform: translate3d(15%,0,-100px);
}

#s1:checked ~ #slide3, #s2:checked ~ #slide4,
#s3:checked ~ #slide5, #s4:checked ~ #slide1,
#s5:checked ~ #slide2 {
  box-shadow: 0 1px 4px 0 rgba(0,0,0,.37);
  transform: translate3d(30%,0,-200px);
}

#slide1 { background-image: url("IMAGES/SLIDES/image1.jpg");
          background-size: cover;}
#slide2 { background-image: url("IMAGES/SLIDES/image2.png");
          background-size: cover;}
#slide3 { background-image: url("IMAGES/SLIDES/image3.jpg");
          background-size: cover;}
#slide4 { background-image: url("IMAGES/SLIDES/fb1.png");
          background-size: cover; }
#slide5 { background-image: url("IMAGES/SLIDES/fb3.png");
          background-size: cover; }

.services-p::before,
.services-p::after {
    content: "";
    position:absolute;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
}

.services-p::before {
    text-transform: lowercase;
    background: aqua;
    animation: typewriter 3s steps(23) forwards;
}

@keyframes typewriter {
    to{
        left: 100%;
        height: 100%;
    }
}

.box {
    margin-top: 10%;
    margin-left: 40%;
    margin-right: 30%;
    position: relative;
    width: 200px;
    height: 200px;
    transform-style: preserve-3d;
    animation: animate 20s linear infinite;
}

@keyframes animate {
    0% {
        transform: perspective(1000px) rotateY(0deg);
    }
    100% {
        transform: perspective(1000px) rotateY(360deg);
    }
}

.box span {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    transform-origin: center;
    transform-style: preserve-3d;
    transform: rotateY(calc(var(--i) * 45deg)) translateZ(400px);
    -webkit-box-reflect: below 0px linear-gradient(transparent, transparent, #0004);
}

.box span img {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    padding:0%;
}
`