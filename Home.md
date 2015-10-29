`
import {isLayoutSizeDefined} from '../../../src/layout';
import {loadPromise} from '../../../src/event-helper';


/* extend the base element class and override the layoutCallback function */

class AmpChaseLogon extends AMP.BaseElement {

    /** @override */
    createdCallback() {
        // if we want to preconnect to some URL but I am not sure what that would do.
        // it is asking that we override this to speed up rendering
        this.preconnect.url('someurl');
    }

    /** @override */
    isLayoutSupported(layout) {
        return isLayoutSizeDefined(layout);
    }

    /** @override */
    layoutCallback() {

        let baseUrl= 'https://dev1-securecdn.cig.chase.com/weblight/1.0.1-170';
        /* here we populate the element */

        // add a service call ajax call in case we figure out calling services
        let ajaxCall = function(url, options){
           console.log("TODO later ...");
        };
        // set a DOM property or text attribute
        let set = function (el, att, string) {
            if (typeof el[att] === 'string') {
                el[att] = string;
            } else {
                el.setAttribute(att, string);
            }
        };

        // create a function that creates DOM elements
        let make = function (obj) {
            let el = false, tag, att;
            for (tag in obj) {
                el = document.createElement(tag);
                for (att in obj[tag]) {
                    if (typeof obj[tag][att] === 'string') {
                        set(el, att, obj[tag][att]);
                    }
                }
                break;
            }
            return el;
        };

        let parent = make({'div':{}});

        let renderForm = function(){
            // the bulk of the work here
            // start setting our class name
            let className = '-container-classname';
            // the parent of the logon page
            parent.className = className;
            // the container of the logon elements
            let container = make({'span':{
                'className': '-classname'
            }});

            // create element and add to the container
            let img = make({'img':{
                'src': 'someURLl',
                'className': '-someClassName'
            }});
            container.appendChild(img);

            // add the container to the parent of all
            parent.appendChild(container);

            // listen for submits later so far I am attaching it to parent but I will attach it to the submit button
            parent.addEventListener('click', function (e) {
                let el = e.target;
                let username = el.getAttribute('username');
                let passwd = el.getAttribute('passwd');
                let service = baseUrl+'/svc/wl/mfasa/auth/fcc/login';
                ajaxCall(service, {'UserName' : username, 'paassWord': passwd});
                // now call ajax call after building the form and based on return redirect to dashbaord
                e.preventDefault();
            });
        };

        // render the form
        return renderForm();

    }
};

/* this function actually calls browser to create a custom element */
AMP.registerElement('amp-logon', AmpChaseLogon, $CSS$);
`

=========

 <!-- Startup image for web apps -->
    <link rel="apple-touch-startup-image" href="https://dev1-securecdn.cig.chase.com/weblight/1.0.1-170/common/assets/img/splash/ipad-landscape.png" media="screen and (min-device-width: 481px) and (max-device-width: 1024px) and (orientation:landscape)">
    <link rel="apple-touch-startup-image" href="https://dev1-securecdn.cig.chase.com/weblight/1.0.1-170/common/assets/img/splash/ipad-portrait.png" media="screen and (min-device-width: 481px) and (max-device-width: 1024px) and (orientation:portrait)">
    <link rel="apple-touch-startup-image" href="https://dev1-securecdn.cig.chase.com/weblight/1.0.1-170/common/assets/img/splash/iphone.png" media="screen and (max-device-width: 320px)">



    <main id="logon-content" data-has-view="true">
        <div class="container logon">
            <div>
                <div class="jpui background image fixed " id="geoImage">
                    <style type="text/css">
                        .jpui.background.image {
                            background-image: url(https://securecdn-qa1.jpmchase.net/content/geo-images/images/background.mobile.day.6.jpeg/43021.jpeg);
                            filter: progid:DXImageTransform.Microsoft.AlphaImageLoader(src='https://securecdn-qa1.jpmchase.net/content/geo-images/images/background.mobile.day.6.jpeg/43021.jpeg', sizingMethod='scale');
                            -ms-filter: progid:DXImageTransform.Microsoft.AlphaImageLoader(src='https://securecdn-qa1.jpmchase.net/content/geo-images/images/background.mobile.day.6.jpeg/43021.jpeg', sizingMethod='scale');
                        }
                        @media (min-width:568px) {
                            .jpui.background.image{background-image:url(https://securecdn-qa1.jpmchase.net/content/geo-images/images/background.mobile.day.6.jpeg/43021.jpeg);  }
                        }
                        @media (min-width:768px) {
                            .jpui.background.image{background-image:url(https://securecdn-qa1.jpmchase.net/content/geo-images/images/background.tablet.day.6.jpeg/43021.jpeg); }
                        }
                        @media (min-width:1024px) { .jpui.background.image{background-image:url(https://securecdn-qa1.jpmchase.net/content/geo-images/images/background.desktop.day.6.jpeg/43021.jpeg); }
                        }
                    </style>
                </div>
            </div>
            <div class="row"><div id="logoffbox" class="col-xs-12 col-md-6 col-md-offset-3 logoff hidden">
                <div class="jpui raised segment">
                    <div class="row">
                        <div class="col-xs-10 col-xs-offset-1">
                            <h3 tabindex="-1" id="logoff-header" class="u-focus in-progress">You're being signed out.</h3>
                        </div>
                    </div>
                    <div class="row">
                        <div class="col-xs-12">
                            <div class="progress">
                                <div class="bar">

                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
                <div id="logonbox" class="col-xs-12 col-sm-6 col-sm-offset-3 logon-box ">
                    <div class="jpui raised segment">
                        <div class="row">
                            <div class="col-xs-10 col-xs-offset-1">
                                <form id="login-form" method="POST" novalidate="">
                                    <div id="validator-error-header" class="hide-xs">
                                        <div id="undefined" class="jpui error inverted primary alert error ">
                                            <div class="icon"><span id="type-icon-" class="jpui iconwrap ">
                                                <span class="util accessible-text" id="accessible-type-icon-"></span>
                                                <i class="jpui exclamation-color icon " aria-hidden="true">

                                                </i> </span>
                                            </div>
                                            <div class="icon background"></div>
                                            <div class="content wrap" aria-labelledby="inner-">
                                                <h2 class="title" tabindex="-1" id="inner-"><span id="icon-" class="util accessible-text ">Important: </span></h2>
                                            </div>
                                        </div>
                                    </div>
                                    <label for="userId" class="util accessible-text logon-xs-toggle" data-attr="LOGON.userIdPlaceholder"><span class="accessible-text hidden errorAdaText" id="idcodelabel"></span>User name</label>
                                    <input data-attr="LOGON.userId" id="userId" class="jpui input logon-xs-toggle" type="text" name="user" placeholder="mb*****er" validate="userId" value="">
                                    <label for="password" class="util accessible-text logon-xs-toggle error" data-attr="LOGON.passwordPlaceholder"><span class="accessible-text hidden errorAdaText" id="idcodelabel">Error:</span>Password</label>
                                    <input data-attr="LOGON.password" id="password" class="jpui input logon-xs-toggle clientSideError" type="password" name="password" placeholder="Password" autocomplete="off" validate="password" data-required="required" value="">
                                    <div class="row logon-xs-toggle">
                                        <div class="col-xs-9 col-xs-push-3">
                                            <div class="jpui checkbox">
                                                <input data-attr="LOGON.rememberMyUserId" id="rememberMe" type="checkbox" value="on">
                                                <label for="rememberMe" data-attr="LOGON.rememberMyUserIdLabel">
                                                    <span class="checkbox-label" id="rememberMeLabel">Remember me</span>
                                                    <span id="rememberMeAda" class="util accessible-text" data-attr="LOGON.rememberMyUserIdAda">This checked box means that we will remember your user name.</span>
                                                    <div><i class="jpui checkmark icon"></i></div>
                                                </label>
                                            </div>
                                        </div>
                                    </div>
                                    <button data-attr="LOGON.logonToLandingPage" id="login-button" class="jpui fluid primary button" type="submit"><div class="label">Sign in
                                    </div>
                                    </button>
                                    <a href="#" data-attr="LOGON.forgotPasswordNavigation" id="forgotPassword" class="jpui primary link no-underline">Forgot user name/password?  <i class="jpui progressright icon end-icon " aria-hidden="true"></i></a>
                                    <a href="#" data-attr="LOGON.enrollNavigation" class="jpui primary link last no-underline">Not enrolled? Sign up now. <i class="jpui progressright icon end-icon " aria-hidden="true"></i></a>
                                </form>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </main>
    <footer id="logon-footer" class="logon-footer" data-has-view="true">
        <div class="footer-container" style="position: absolute;">
            <div class="container"><div class="social-links row">
                <div class="col-xs-12"><span class="follow-us-text">Follow us:</span>
                    <ul class="icon-links">
                        <li class="facebook"><a href="#" data-attr="LOGON_FOOTER_MENU.requestChaseFacebook">
                            <i class="jpui facebook icon footer " aria-hidden="true">

                            </i>
                            <span class="util accessible-text" data-attr="LOGON_FOOTER_MENU.requestChaseFacebookAda">Facebook</span></a>
                        </li>
                        <li class="twitter"><a href="#" data-attr="LOGON_FOOTER_MENU.requestChaseTwitter">
                            <i class="jpui twitter icon footer " aria-hidden="true">

                            </i>
                            <span class="util accessible-text" data-attr="LOGON_FOOTER_MENU.requestChaseTwitterAda">Twitter</span></a>
                        </li>
                        <li class="youtube"><a href="#" data-attr="LOGON_FOOTER_MENU.requestChaseYouTube">
                            <i class="jpui youtube icon footer " aria-hidden="true">

                            </i>
                            <span class="util accessible-text" data-attr="LOGON_FOOTER_MENU.requestChaseYouTubeAda">YouTube</span></a>
                        </li>
                        <li class="linkedin"><a href="#" data-attr="LOGON_FOOTER_MENU.requestChaseLinkedIn">
                            <i class="jpui linkedin icon footer " aria-hidden="true">

                            </i>
                            <span class="util accessible-text" data-attr="LOGON_FOOTER_MENU.requestChaseLinkedInAda">LinkedIn</span></a>
                        </li>
                    </ul>
                </div>
            </div>
                <div class="footer-links row">
                    <div class="col-xs-12">
                        <ul>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestContactUs">Contact us</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestPrivacyNotice">Privacy</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestSecurity">Security</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestTermsOfUse">Terms of use</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestAccessibility">Our commitment to accessibility</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestMortgageLoanOriginators">SAFE Act: Chase Mortgage Loan Originators</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestHomeMortgageDisclosureAct">Home Mortgage Disclosure Act (HMDA)</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestAboutChase">About Chase</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestJpMorgan">J.P. Morgan</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestJpMorganChaseCo">JPMorgan Chase &amp; Co.</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestCareers">Careers</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestEspanol">Español</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestChaseCanada">Chase Canada</a></li>
                            <li><a href="#" data-attr="LOGON_FOOTER_MENU.requestSiteMap">Site map</a></li>
                            <li>Member FDIC</li>
                            <li><i class="jpui equal-housing-lender icon " aria-hidden="true"></i> Equal Housing Lender</li>
                            <li class="copyright-label">© 2015 JPMorgan Chase &amp; Co.</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </footer>
</div>
<div id="languageSupportDisclaimer"></div>
<div id="overlay" data-has-view="true"></div>
<div id="siteExitWarning"></div>
<div id="serviceErrorModal"></div>
<div id="sessionTimeoutModal"></div>
<div id="scenario"></div>


======

<!doctype html>
<html ⚡>
<head>
    <meta charset="utf-8">

    <title>Chase Logon</title>

    <link rel="canonical" href="amps.html">

    <meta name="viewport" content="width=device-width,minimum-scale=1,initial-scale=1">

    <link href='https://fonts.googleapis.com/css?family=Questrial' rel='stylesheet' type='text/css'>

    <script async custom-element="amp-instagram" src="./chaseLogon.js"></script>

    <style amp-custom>
        body {
            background-color: red;
        }
    </style>
    <style>
         body {opacity: 0}
    </style>
    <noscript>
        <style>
            body {opacity: 1}
        </style>
    </noscript>

    <!-- amp script - must be included in every html file -->
    <script async src="https://cdn.ampproject.org/v0.js"></script>
</head>
<body>



<h2>Chase Logon</h2>

<amp-logon
        data-shortcode="fBwFP"
        width="381"
        height="381"
        layout="responsive">
</amp-logon>

<amp-logon
        data-shortcode="6f8K16iZiK"
        width="500"
        height="500"
        layout="responsive">
</amp-logon>

</body>
</html>


