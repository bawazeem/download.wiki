html,
body,
.homepage {
    height: 100%;
}
/* Import each of the features here */
.mfa .text.centered {
    text-align: center;
}
.mfa .text.right {
    text-align: right;
}
.mfa .text.small {
    font-size: 0.85714286em !important;
    font-weight: 600;
}
.mfa .text.blue {
    color: #126bc5;
    font-style: normal;
}
.mfa .text.inline {
    vertical-align: middle;
}
.mfa .text.inline a {
    color: #126bc5;
    text-decoration: none;
}
.mfa .hidden {
    display: none !important;
}
.mfa .linked-label {
    font-size: 14px !important;
    display: block !important;
    margin: 1em 0;
    padding: 0;
    line-height: 1.1em;
}
.mfa input:-moz-focusring {
    outline: 1px dotted;
}
.logon .hidden {
    display: none !important;
}
.margin-bottom-20px {
    margin-bottom: 1.42857143em !important;
}
.margin-top-20px {
    margin-top: 1.42857143em !important;
    display: block;
}
.clear-padding {
    padding-left: 0;
    padding-right: 0;
}
.vertical-padding {
    padding-top: 0.5em;
    padding-bottom: 0.5em;
}
.u-no-outline:focus {
    outline: none;
}
.jpui.no-underline {
    text-decoration: none;
}
.jpui.no-underline .icon {
    font-size: .75em;
}
@media only screen and (min-width: 768px) {
    .container-sm-height {
        display: table;
        padding-left: 0;
        padding-right: 0;
        width: 100%;
        table-layout: fixed;
    }
    .row-sm-height {
        display: table-row;
    }
    .col-sm-height {
        display: table-cell;
        float: none;
    }
    .col-top {
        vertical-align: top;
    }
    .col-middle {
        vertical-align: middle;
    }
    .col-bottom {
        vertical-align: baseline;
    }
    .col-test {
        vertical-align: baseline;
    }
}
.util.high-contrast {
    color: transparent;
}
.logon.header {
    padding: 18px 0;
    text-align: center;
}
@media only screen and (min-width: 768px) {
    .logon.header {
        padding: 1.5em 0;
    }
}
.logon.header.jpui.transparent.bar {
    background-color: transparent;
    background-image: -webkit-linear-gradient(top, rgba(0, 0, 0, 0.7) 0%, rgba(0, 0, 0, 0.5) 50%, rgba(0, 0, 0, 0) 100%);
    background-image: -moz-linear-gradient(top, rgba(0, 0, 0, 0.7) 0%, rgba(0, 0, 0, 0.5) 50%, rgba(0, 0, 0, 0) 100%);
    background-image: -o-linear-gradient(top, rgba(0, 0, 0, 0.7) 0%, rgba(0, 0, 0, 0.5) 50%, rgba(0, 0, 0, 0) 100%);
    background-image: linear-gradient(to bottom, rgba(0, 0, 0, 0.7) 0%, rgba(0, 0, 0, 0.5) 50%, rgba(0, 0, 0, 0) 100%);
}
.logon.header .chase.logo {
    width: 220px;
    margin: 0 auto;
    text-align: center;
}
.logon.header .chase.logo a {
    display: inline-block;
    width: 100%;
    height: 2.2em;
    background: url('../../common/assets/img/logos/wordmark-white.png') no-repeat;
    background-image: url('../../common/assets/img/logos/wordmark-white.svg');
    background-position: center center;
}
.logon.header .chase.logo a:focus {
    outline-color: #ffffff;
}
.footer-container {
    background: #fff;
    font-size: 14px;
    padding: 1em 0;
    position: static;
    margin-top: 50px;
    bottom: 0;
    left: 0;
    right: 0;
}
@media all and (min-height: 992px) and (max-height: 1023px) {
    .footer-container {
        margin-top: 142px;
        position: absolute;
    }
}
@media all and (min-height: 1024px) {
    .footer-container {
        position: absolute;
        margin-top: 220px;
    }
}
.footer-container ul {
    list-style: none;
    padding: 0;
    margin: 0;
}
.footer-container li {
    display: inline-block;
    margin-right: 16px;
}
.footer-container a,
.footer-container a:visited {
    text-decoration: none;
    color: #757575;
    transition: color 400ms ease;
}
.footer-container a:hover,
.footer-container a:visited:hover {
    color: #414042;
}
.footer-container .social-links {
    text-align: center;
    border-bottom: 1px solid #cccccc;
    padding-top: 6px;
    padding-bottom: 12px;
    margin-bottom: 26px;
}
.footer-container .social-links .follow-us-text {
    display: inline-block;
    vertical-align: middle;
    font-size: 1.125em;
    color: #717171;
}
.footer-container .social-links ul.icon-links {
    display: inline-block;
    vertical-align: middle;
    margin: 0 auto;
}
.footer-container .social-links li {
    margin-left: 10px;
    margin-right: 0;
    width: 1.6em;
    vertical-align: middle;
}
.footer-container .social-links a {
    color: #717171;
    display: inline-block;
}
.footer-container .social-links a:hover {
    color: #414042;
}
.footer-container .social-links .icon.footer {
    font-size: 1.6em;
}
.footer-container .footer-links ul {
    text-align: center;
}
.footer-container .footer-links li {
    color: #757575;
    margin-bottom: 10px;
    font-size: 0.75em;
}
.footer-container .footer-links .equal-housing-lender {
    font-size: 1.7em;
}
.footer-container .footer-links .copyright-label {
    width: 100%;
}
.logon {
    /*  If you really need to define app specific css this is place to do it. */
    font-size: 14px;
}
.logon .logon-box {
    margin-top: 10px;
}
@media only screen and (min-width: 768px) {
    .logon .logon-box {
        margin-top: 60px;
    }
}
@media only screen and (min-width: 992px) {
    .logon .logon-box {
        margin-top: 80px;
    }
}
.logon h3 {
    font-size: 1.28571429em;
    color: #717171;
    font-weight: 200;
    margin: 0;
    line-height: 110%;
}
@media only screen and (min-width: 768px) {
    .logon h3 {
        font-size: 1.42857143em;
    }
}
@media only screen and (min-width: 1200px) {
    .logon h3 {
        font-size: 1.71428571em;
    }
}
.logon .jpui.primary.link {
    font-weight: normal;
    text-decoration: none;
    display: inline-block;
    margin: 0 0 10px 0;
    font-size: 1em;
}
@media only screen and (min-width: 992px) {
    .logon .jpui.primary.link {
        font-size: 1.14285714em;
        white-space: normal;
    }
}
.logon .jpui.primary.link.last {
    margin: 0;
}
.logon .jpui.primary.link:hover {
    color: #0092ff !important;
}
.logon .jpui.primary.link:active {
    color: #004c96 !important;
}
.logon .jpui.primary.link:focus {
    outline: dashed 1px #717171;
}
.logon .jpui.primary.link:-moz-focusring {
    outline: 1px dashed #717171;
}
.logon .jpui.raised.segment {
    background: rgba(255, 255, 255, 0.96);
    border-radius: 5px;
    padding: 1.42857143em 8px 1.42857143em 8px;
    max-width: 384px !important;
    overflow: visible !important;
    margin: 0 auto;
}
.logon .jpui.input {
    color: #666666;
    font-size: 1.28571429em;
    width: 100%;
    background: none;
    border: none;
    border-bottom: 1px solid #cccccc;
    padding: 5px;
    margin: 10px 0;
}
.logon .jpui.context.link {
    color: #126bc5;
}
.logon .jpui.button.primary {
    border-radius: 5px;
    background: #0b6efd !important;
    color: #fff;
    font-size: 1.28571429em;
    font-weight: 600;
    margin: 25px 0 20px 0;
}
@media only screen and (min-width: 768px) {
    .logon .jpui.button.primary {
        margin: 13px 0;
    }
}
.logon .jpui.button.primary:hover {
    opacity: 1;
    background: #0092ff !important;
}
.logon .jpui.button.primary:active {
    background: #004c96 !important;
}
.logon .jpui.button.primary:-moz-focusring {
    outline: 1px dashed #0092ff;
}
.logon .jpui.button.primary .label {
    line-height: 49px;
}
.logon .jpui .checkbox {
    margin-top: 2px;
    float: right;
}
.logon .jpui .checkbox .checkbox-label {
    font-size: 1em;
    color: #666;
    margin-right: .7777em;
}
.logon .accessible-text {
    position: absolute !important;
    clip: rect(1px 1px 1px 1px);
    /* IE6, IE7 */
    clip: rect(1px, 1px, 1px, 1px);
    padding: 0 !important;
    border: 0 !important;
    height: 1px !important;
    width: 1px !important;
    overflow: hidden;
}
.logon .jpui.error.alert {
    background: transparent !important;
    color: #bf2155 !important;
    padding: 0;
    font-size: 14px;
    margin-bottom: 1em;
}
.logon .jpui.error.input {
    color: #666666 !important;
    border: 2px solid #bf2155 !important;
}
.logon input:focus,
.logon a:focus {
    -moz-box-shadow: 0 0 7px #126bc5;
}
.logoff {
    opacity: 0;
    margin-top: 12em;
}
@media only screen and (min-width: 768px) {
    .logoff {
        margin-top: 15.7em;
    }
}
.logoff .jpui.raised.segment {
    padding: 0;
    max-width: none;
    border: none;
    overflow: hidden !important;
}
.logoff .col-xs-10.col-xs-offset-1 {
    padding: 2.3em 0;
}
.logoff h3 {
    width: 100%;
    text-align: center;
    font-size: 1.42857143em;
    color: #717171;
    font-weight: 200;
}
@media only screen and (min-width: 768px) {
    .logoff h3 {
        font-size: 1.71428571em;
    }
}
.logoff h3:focus {
    outline: none;
}
.logoff .progress {
    width: 100%;
    height: 5px;
    background: #cbcbcb;
    border-bottom-left-radius: 5px;
    border-bottom-right-radius: 5px;
}
.logoff .progress .bar {
    display: block;
    width: 100%;
    height: 100%;
    background: #2ca853;
    -webkit-transform: translateX(-100%);
    -o-transform: translateX(-100%);
    transform: translateX(-100%);
}
.homepage {
    height: 100%;
    overflow: auto;
    overflow-x: hidden;
}
.mfa {
    font-size: 14px;
}
.mfa p {
    font-size: 14px;
}
.mfa a {
    color: #126bc5;
}
.mfa a:visited {
    color: #126bc5;
}
@media only screen and (min-width: 768px) {
    .mfa .inside-container {
        margin-bottom: 128px;
    }
}
.mfa .jpui.panel.primary .content-container {
    box-shadow: 0 0 3px 3px rgba(102, 102, 102, 0.4);
}
.mfa .jpui.panel.primary h1.header {
    background: #0b6efd;
    color: #FFF;
    border: none;
    padding: .7em 1em;
    margin: 0 -12px;
    font-weight: 200;
    font-size: 1.71428571em;
}
@media only screen and (min-width: 992px) {
    .mfa .jpui.panel.primary h1.header {
        font-size: 1.85714286em;
    }
}
.mfa .jpui.panel.primary .body {
    padding: 0;
    color: #414042;
}
.mfa .jpui.panel.primary .body:after,
.mfa .jpui.panel.primary .body:before {
    clear: both;
    content: " ";
    display: table;
}
.mfa .jpui.panel.primary .body h3 {
    font-weight: 200;
    display: inline-block;
    color: #717171;
    margin-top: 0;
    line-height: 1.3em;
    font-size: 1.28571429em;
}
@media only screen and (min-width: 768px) {
    .mfa .jpui.panel.primary .body h3 {
        font-size: 1.42857143em;
    }
}
@media only screen and (min-width: 1200px) {
    .mfa .jpui.panel.primary .body h3 {
        font-size: 1.71428571em;
    }
}
.mfa .jpui.panel.primary .body p {
    font-size: 14px;
    line-height: 1.57142857em;
    margin-bottom: 1.42857143em;
}
.mfa .jpui.dropdown {
    color: #333;
    font-size: 1em;
}
.mfa .jpui.button {
    background: #ededed;
    color: #666;
    border-radius: 5px;
}
.mfa .jpui.button:hover {
    opacity: 1;
    background: #ccc;
}
.mfa .jpui.button.primary {
    background: #0b6efd !important;
    color: #fff;
}
.mfa .jpui.button.primary:hover {
    background: #0092ff !important;
}
.mfa .jpui.button.primary:active {
    background: #004c96 !important;
}
.mfa .input-row {
    margin: 1em 0 .5em 0;
}
.mfa .row.userid {
    margin-bottom: 2em;
}
.mfa .user {
    padding: .7em 0;
    margin: .4em 0;
    display: inline-block;
}
.mfa .password-requirements {
    margin-top: 22px;
}
.mfa .password-requirements h4 {
    font-weight: 700;
    margin: 1em 0 .4em 0;
}
.mfa .password-requirements ul {
    padding: .4em 0;
    margin: 0;
    margin-left: 16px;
    list-style-position: outside;
}
.mfa .password-requirements ul li {
    margin-bottom: .5em;
}
.mfa .jpui.input.clientSideError:focus {
    outline: none !important;
}
.mfa .accessible-text {
    position: absolute !important;
    clip: rect(1px 1px 1px 1px);
    /* IE6, IE7 */
    clip: rect(1px, 1px, 1px, 1px);
    padding: 0 !important;
    border: 0 !important;
    height: 1px !important;
    width: 1px !important;
    overflow: hidden;
}
.password-reset .group {
    display: none;
}
.password-reset .group.active {
    display: block;
}
@media only screen and (min-width: 768px) {
    .password-reset .label-column {
        text-align: right;
    }
}
.password-reset .label-column .label {
    display: inline-block;
    margin: 0;
}
@media only screen and (min-width: 768px) {
    .password-reset .label-column .label {
        padding: .7em 0;
        margin: .4em .5em;
    }
}
.password-reset p.toggle-paragraph {
    margin: 0 !important;
}
.password-reset .toggle-link {
    text-decoration: none;
}
.password-reset .form-column {
    position: relative;
}
.password-reset .form-column div {
    position: relative;
}
.password-reset .form-column p {
    margin: 1em 0;
}
.password-reset .form-column label.customer-identification-number,
.password-reset .form-column p.customer-identification-number {
    margin-top: 10px !important;
}
.password-reset .radio-text-group {
    margin: 1em 0 .5em 0;
}
.password-reset .radio-text-group .jpui.label {
    color: #717171;
    line-height: normal;
}
.password-reset .radio-text-group p.form-context {
    color: #717171;
    margin: 0 0 1em .5em;
}
.password-reset .fieldgroup > div,
.password-reset .fielditem {
    padding-top: .325em;
    padding-bottom: .325em;
}
.password-reset p.form-context {
    font-size: .875em !important;
    margin-top: 0;
}
.password-reset .user-ids.jpui.label {
    line-height: 2.5em;
    margin: 0;
}
.password-reset .user-ids-dropdown {
    width: 40%;
}
.password-reset .fieldset-header {
    color: #414042;
    font-size: 14px;
    margin: 0;
    display: inline-block;
}
.password-reset .jpui.label.phone-mask {
    color: #717171;
    padding: .25em 0;
    margin: 0;
    line-height: normal;
}
@media only screen and (min-width: 768px) {
    .password-reset .customer-question {
        text-align: right;
        margin-top: -17px;
    }
}
.password-reset .jpui.label.account-type-label {
    margin-top: 2em;
}
@media only screen and (min-width: 768px) {
    .password-reset .jpui.label.account-type-label {
        margin-top: 0;
    }
}
.password-reset.reset-code h3 {
    margin-top: 8px !important;
    margin-bottom: 0;
}
@media only screen and (min-width: 768px) {
    .password-reset.reset-code .otp-code {
        margin-top: 10px;
        margin-bottom: 20px;
    }
}
#overlay .outdated-browser h1 {
    font-weight: 200;
    margin-bottom: 1em;
    text-align: left;
    color: #bf2155 !important;
}
#overlay .outdated-browser p {
    margin-bottom: 2em;
}
#overlay .outdated-browser .small {
    font-size: .75em;
    margin-top: 2em;
}
#overlay .outdated-browser ul li {
    margin-bottom: .5em;
}
#overlay .outdated-browser div p {
    margin-bottom: 1.25em;
}
#overlay .outdated-browser .browsers {
    margin-bottom: 2em;
}
#overlay .outdated-browser .browsers .col-xs-6 {
    text-align: center;
    height: 150px;
}
#overlay .outdated-browser .browsers a {
    color: #126bc5;
    text-decoration: none;
    display: inline-block;
    margin-top: .5em;
}
#overlay .outdated-browser .seurat-preview {
    text-align: center;
}
#overlay .outdated-browser .seurat-preview img {
    margin-bottom: 1.75em;
}
#overlay .outdated-browser .seurat-preview p {
    margin-bottom: 2em;
}
.suspended-advisory p {
    margin-left: 5em;
    margin-right: 5em;
    margin-bottom: 1em !important;
}
.suspended-advisory p:first-child,
.suspended-advisory p:last-child {
    margin-left: 0;
    margin-right: 0;
    margin-bottom: 1.5em !important;
    line-height: 1.6em;
}
@media only screen and (min-width: 768px) {
    .progressBar .show-sm {
        display: table-cell !important;
    }
}
.progressBar h2 {
    font-size: 1.3em;
    font-weight: 200;
    color: #717171;
    margin: .5em 0;
}
@media only screen and (min-width: 768px) {
    .progressBar h2 {
        margin: 1.14285714em 0;
    }
}
.progressBar .clear-padding {
    padding-left: 8px;
    padding-right: 8px;
}
@media only screen and (min-width: 768px) {
    .progressBar .clear-padding {
        padding: 0;
    }
}
.jpui.progress ol {
    overflow: hidden;
    height: 8px;
    padding: 0;
    margin: 1em 0 0;
}
@media only screen and (min-width: 768px) {
    .jpui.progress ol {
        margin: 0;
    }
}
.jpui.progress li.bars {
    float: left;
    display: block;
    background: #ffffff;
    border: 1px solid #919191;
    list-style: none;
    height: 100%;
    margin: 0 1%;
}
@media only screen and (min-width: 768px) {
    .jpui.progress li.bars {
        margin: 0 1%;
    }
}
.jpui.progress li.bars:first-child {
    margin-left: 0;
}
.jpui.progress li.bars:last-child {
    margin-right: 0;
}
.jpui.progress li.bars.current {
    background: #0b6efd;
    border: 5px solid transparent;
}
.jpui.progress.steps-1 li.bars {
    width: 100%;
}
.jpui.progress.steps-2 li.bars {
    width: 49%;
}
.jpui.progress.steps-3 li.bars {
    width: 31.66%;
}
@media only screen and (min-width: 768px) {
    .jpui.progress.steps-3 li.bars {
        width: 32%;
    }
}
.jpui.progress.steps-4 li.bars {
    width: 23%;
}
@media only screen and (min-width: 768px) {
    .jpui.progress.steps-4 li.bars {
        width: 23.5%;
    }
}
.mfa .jpui.tooltip-module {
    display: inline-block;
}
.mfa .jpui.tooltip-module a.trigger {
    display: inline-block;
    text-decoration: none;
    font-size: 14px;
    vertical-align: top;
}
.mfa .jpui.tooltip-module .body-container {
    display: none;
    position: absolute;
    margin-top: 10px;
    margin-left: -27px;
    z-index: 9999;
    min-width: 194px;
    max-width: 388px;
}
@media only screen and (min-width: 768px) {
    .mfa .jpui.tooltip-module .body-container {
        min-width: 144px;
        max-width: 288px;
    }
}
@media only screen and (min-width: 992px) {
    .mfa .jpui.tooltip-module .body-container {
        min-width: 175px;
        max-width: 350px;
    }
}
.mfa .jpui.tooltip-module .body-container .jpui.body.label.pointing {
    padding: 12px 36px 12px 16px;
    background: #e6e5de;
    white-space: normal;
}
.mfa .jpui.tooltip-module .body-container .jpui.body.label.pointing::before {
    background: #e6e5de;
}
.mfa .jpui.tooltip-module .body-container p {
    font-size: 1em !important;
    line-height: 1.5em !important;
    margin-bottom: 0 !important;
    color: #414042;
}
.mfa .jpui.tooltip-module .body-container a.close {
    position: absolute;
    top: 5px;
    right: 5px;
    color: #4D4D4D;
    font-size: 1em;
    display: block !important;
}
.mfa .jpui.tooltip-module .body-container a.close i {
    display: block !important;
}
.mfa .jpui.tooltip-module .body-container.active {
    display: block;
}
.clientSideError:-ms-input-placeholder {
    color: #666666 !important;
}
.mfa .jpui.alert.primary.error.inverted,
.logon-box .jpui.alert.primary.error.inverted {
    padding: 0 !important;
    border: none !important;
    overflow: hidden;
}
.mfa .jpui.alert.primary.error.inverted .text,
.logon-box .jpui.alert.primary.error.inverted .text {
    margin-top: 0;
}
.mfa .jpui.alert.primary.error.inverted .text h3,
.logon-box .jpui.alert.primary.error.inverted .text h3 {
    color: #bf2155;
    font-size: 22px;
    line-height: 1.2em;
    font-weight: 200;
    margin: 0 0 10px;
}
.mfa .jpui.alert.primary.error.inverted .text p,
.logon-box .jpui.alert.primary.error.inverted .text p {
    font-size: 1.14285714em !important;
    color: #717171 !important;
    margin: 0;
}
.mfa .jpui.alert.primary.error.inverted .content.wrap .title,
.logon-box .jpui.alert.primary.error.inverted .content.wrap .title {
    color: #bf2155;
    line-height: 1.2em;
    outline: none !important;
}
.mfa .jpui.label.error,
.logon-box .jpui.label.error {
    color: #bf2155 !important;
    background: none !important;
    border-radius: 0 !important;
    text-transform: none !important;
    line-height: normal;
    white-space: normal;
}
.mfa .jpui.error.pointing,
.logon-box .jpui.error.pointing {
    width: 100%;
    padding: 1em;
    margin: 0;
    font-size: 14px;
    position: absolute;
    top: 8px;
    bottom: auto;
    z-index: 100;
    border-radius: 2px;
    color: #fff !important;
    background: #bf2155 !important;
}
.mfa .jpui.error.pointing:before,
.logon-box .jpui.error.pointing:before {
    z-index: -10;
    top: -4px;
}
.mfa .jpui.error.pointing.below,
.logon-box .jpui.error.pointing.below {
    bottom: 16px;
    top: auto;
}
.mfa .jpui.error.pointing.below:before,
.logon-box .jpui.error.pointing.below:before {
    bottom: -4px;
    top: auto;
}
.mfa .jpui.input.clientSideError,
.logon-box .jpui.input.clientSideError {
    box-shadow: 2px 2px 0px #bf2155, 2px -2px 0px #bf2155, -2px 2px 0px #bf2155, -2px -2px 0px #bf2155;
}
.mfa .label-column .jpui.label.error,
.logon-box .label-column .jpui.label.error {
    line-height: 3.42857143em;
}
.mfa .jpui.modal,
#overlay .jpui.modal,
#serviceErrorModal .jpui.modal {
    margin: 0 !important;
    padding-top: 0 !important;
    overflow: auto !important;
    font-family: 'Open Sans', sans-serif;
    text-align: justify;
    opacity: 1;
    background: rgba(255, 255, 255, 0.96);
}
.mfa .jpui.modal.improved,
#overlay .jpui.modal.improved,
#serviceErrorModal .jpui.modal.improved {
    opacity: 0;
    visibility: hidden;
    display: none;
}
.mfa .jpui.modal.improved.active,
#overlay .jpui.modal.improved.active,
#serviceErrorModal .jpui.modal.improved.active {
    opacity: 1;
    visibility: visible;
    display: block;
    z-index: 1000;
}
.mfa .jpui.modal .modal-body,
#overlay .jpui.modal .modal-body,
#serviceErrorModal .jpui.modal .modal-body {
    position: relative;
    padding-top: 0;
}
@media only screen and (min-width: 768px) {
    .mfa .jpui.modal .modal-body,
    #overlay .jpui.modal .modal-body,
    #serviceErrorModal .jpui.modal .modal-body {
        padding-top: 15%;
    }
}
.mfa .jpui.modal .modal-body.overflow-content,
#overlay .jpui.modal .modal-body.overflow-content,
#serviceErrorModal .jpui.modal .modal-body.overflow-content {
    top: auto;
    -webkit-transform: translateY(0);
    -ms-transform: translateY(0);
    transform: translateY(0);
}
.mfa .jpui.modal .modal-body h1,
#overlay .jpui.modal .modal-body h1,
#serviceErrorModal .jpui.modal .modal-body h1 {
    font-weight: 200;
    color: #666666;
    margin-bottom: 0.85714286em;
    font-size: 1.71428571em;
}
@media only screen and (min-width: 768px) {
    .mfa .jpui.modal .modal-body h1,
    #overlay .jpui.modal .modal-body h1,
    #serviceErrorModal .jpui.modal .modal-body h1 {
        font-size: 1.85714286em;
    }
}
@media only screen and (min-width: 1200px) {
    .mfa .jpui.modal .modal-body h1,
    #overlay .jpui.modal .modal-body h1,
    #serviceErrorModal .jpui.modal .modal-body h1 {
        font-size: 2.28571429em;
    }
}
.mfa .jpui.modal .modal-body p,
#overlay .jpui.modal .modal-body p,
#serviceErrorModal .jpui.modal .modal-body p {
    font-size: 1em;
    margin-bottom: 1.5em;
    color: #414042;
}
.mfa .jpui.modal .modal-body a,
#overlay .jpui.modal .modal-body a,
#serviceErrorModal .jpui.modal .modal-body a {
    color: #126bc5;
}
.mfa .jpui.modal .modal-body ul,
#overlay .jpui.modal .modal-body ul,
#serviceErrorModal .jpui.modal .modal-body ul {
    line-height: 1.6em;
}
.mfa .jpui.modal .single-button,
#overlay .jpui.modal .single-button,
#serviceErrorModal .jpui.modal .single-button {
    text-align: center;
}
.mfa .jpui.modal a.close,
#overlay .jpui.modal a.close,
#serviceErrorModal .jpui.modal a.close,
.mfa .jpui.modal button.close,
#overlay .jpui.modal button.close,
#serviceErrorModal .jpui.modal button.close {
    background: transparent;
    color: #4D4D4D;
    font-size: 2em;
    text-decoration: none;
    position: absolute;
    top: 0;
    right: 0;
    z-index: 800;
    border: none;
    padding: .5em;
}
.mfa .jpui.modal .jpui.close.icon,
#overlay .jpui.modal .jpui.close.icon,
#serviceErrorModal .jpui.modal .jpui.close.icon {
    text-decoration: none;
}
.mfa .jpui.modal .button.primary,
#overlay .jpui.modal .button.primary,
#serviceErrorModal .jpui.modal .button.primary {
    background: #0b6efd !important;
}
.mfa .jpui.modal .button.primary:hover,
#overlay .jpui.modal .button.primary:hover,
#serviceErrorModal .jpui.modal .button.primary:hover {
    background: #0092ff !important;
}
.mfa .jpui.modal .button.primary:active,
#overlay .jpui.modal .button.primary:active,
#serviceErrorModal .jpui.modal .button.primary:active {
    background: #004c96 !important;
}
.mfa .jpui.modal .single-button,
#overlay .jpui.modal .single-button,
#serviceErrorModal .jpui.modal .single-button {
    text-align: center;
}
.mfa .jpui.modal .accessible-text,
#overlay .jpui.modal .accessible-text,
#serviceErrorModal .jpui.modal .accessible-text {
    position: absolute !important;
    clip: rect(1px 1px 1px 1px);
    /* IE6, IE7 */
    clip: rect(1px, 1px, 1px, 1px);
    padding: 0 !important;
    border: 0 !important;
    height: 1px !important;
    width: 1px !important;
    overflow: hidden;
}
.mfa .button-container,
#overlay .button-container,
#serviceErrorModal .button-container {
    margin-top: 1.25em;
    margin-bottom: 1.875em;
}
.mfa .button-container.alternate,
#overlay .button-container.alternate,
#serviceErrorModal .button-container.alternate {
    margin-top: 1em;
}
@media only screen and (min-width: 768px) {
    .mfa .button-container.alternate,
    #overlay .button-container.alternate,
    #serviceErrorModal .button-container.alternate {
        text-align: left;
    }
}
.mfa .button-container .button,
#overlay .button-container .button,
#serviceErrorModal .button-container .button {
    min-width: inherit;
    margin: .25em;
    width: 100%;
}
#inactiveAccountDialog h1 {
    color: #bf2155 !important;
    display: inline-block;
}
@media only screen and (min-width: 768px) {
    #inactiveAccountDialog h1 {
        font-size: 1.71428571em !important;
    }
}
#language-support-disclaimer-overlay .jpui.button.hidden {
    display: none;
}
.mfa .workflow-button-container,
.logon .workflow-button-container,
.mfa .button-container,
.logon .button-container {
    margin-top: 1.25em;
    margin-bottom: 1.875em;
}
@media only screen and (min-width: 768px) {
    .mfa .workflow-button-container,
    .logon .workflow-button-container,
    .mfa .button-container,
    .logon .button-container {
        margin-top: 0;
        margin-bottom: 0;
        position: absolute;
        left: 0;
        bottom: 32px;
        width: 100%;
    }
}
.mfa .workflow-button-container.alternate,
.logon .workflow-button-container.alternate,
.mfa .button-container.alternate,
.logon .button-container.alternate {
    margin-top: 1em;
}
@media only screen and (min-width: 768px) {
    .mfa .workflow-button-container.alternate,
    .logon .workflow-button-container.alternate,
    .mfa .button-container.alternate,
    .logon .button-container.alternate {
        text-align: left;
    }
}
.mfa .workflow-button-container .button,
.logon .workflow-button-container .button,
.mfa .button-container .button,
.logon .button-container .button {
    min-width: inherit;
    margin: .25em;
    width: 100%;
}
.site-message-wrap {
    background: #bf2155 !important;
}
.site-message-wrap .site-message-brief-block {
    margin: auto;
    max-width: 1440px;
    position: relative;
}
/**
 * Animations
 */
.swipe-container {
    position: absolute;
    overflow: hidden;
    width: 100%;
    height: 100%;
    top: 0;
    left: 0;
}
.swipe-cover {
    background: -webkit-linear-gradient(55deg, #ffffff 0%, #ffffff 69%, rgba(255, 255, 255, 0) 90%);
    background: -moz-linear-gradient(55deg, #ffffff 0%, #ffffff 69%, rgba(255, 255, 255, 0) 90%);
    background: -o-linear-gradient(55deg, #ffffff 0%, #ffffff 69%, rgba(255, 255, 255, 0) 90%);
    background: -ms-linear-gradient(55deg, #ffffff 0%, #ffffff 69%, rgba(255, 255, 255, 0) 90%);
    background: linear-gradient(55deg, #ffffff 0%, #ffffff 69%, rgba(255, 255, 255, 0) 90%);
    width: 200%;
    height: 100%;
    display: block;
    -webkit-transform: translateX(-100%);
    -moz-transform: translateX(-100%);
    -o-transform: translateX(-100%);
    transform: translateX(-100%);
}
.full-page-message {
    width: 100%;
    height: 100%;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 500;
    display: block;
    background: #fff;
    margin: 0;
    overflow: auto;
}
.full-page-message .container {
    padding-top: 0;
}
@media only screen and (min-width: 768px) {
    .full-page-message .container {
        padding-top: 15%;
    }
}
.full-page-message h1 {
    font-weight: 200;
    color: #666666;
    margin-bottom: 0.85714286em;
    font-size: 1.71428571em;
}
@media only screen and (min-width: 768px) {
    .full-page-message h1 {
        font-size: 1.85714286em;
    }
}
@media only screen and (min-width: 1200px) {
    .full-page-message h1 {
        font-size: 2.28571429em;
    }
}
.full-page-message h1 .jpui.icon.error {
    font-size: .7em;
}
.full-page-message p {
    font-size: 1em;
    margin-bottom: 1.5em;
    color: #414042;
}
.full-page-message a {
    color: #126bc5;
}
.full-page-message ul {
    line-height: 1.6em;
}
.full-page-message .single-button {
    text-align: center;
}
.full-page-message .button.primary {
    background: #0b6efd !important;
}
.full-page-message .button.primary:hover {
    background: #0092ff !important;
}
.full-page-message .button.primary:active {
    background: #004c96 !important;
}
::-webkit-input-placeholder {
    color: #666666;
}
::-moz-placeholder {
    color: #666666;
    opacity: 1;
}
:-moz-placeholder {
    color: #666666;
    opacity: 1;
}
:-ms-input-placeholder {
    color: #666666;
}
.logon ::-webkit-input-placeholder {
    color: #666666;
}
.logon ::-moz-placeholder {
    color: #666666;
}
.logon :-moz-placeholder {
    color: #666666;
}
.logon :-ms-input-placeholder {
    color: #666666;
}
.mfa fieldset {
    border: none;
    padding: 0;
    margin: 0;
}
.mfa select {
    width: 100%;
}
/*
 * Blue UI Fixes
 * This files contains fixes still pending in the blue-ui framework.
 * All fixes should be validated or brought into the blue-ui framework.
 *
 */
.jpui.alert.messaging {
    background: transparent !important;
    font-size: 14px;
    margin: 0;
    border-radius: 0;
    padding: 1em 1.42857143em;
}
@media only screen and (min-width: 768px) {
    .jpui.alert.messaging {
        padding: 1em 2.14285714em;
    }
}
.jpui.alert.messaging .title {
    color: #fff;
    margin-top: 0;
    font-size: 1.28571429em;
    font-weight: 400;
}
@media only screen and (min-width: 768px) {
    .jpui.alert.messaging .title {
        font-size: 1.42857143em;
        font-weight: 200;
    }
}
.jpui.alert.messaging .message p,
.jpui.alert.messaging .message ul,
.jpui.alert.messaging .message div {
    font-size: 1.14285714em;
}
.jpui.alert.messaging .jpui.icon.error {
    background-color: #fff !important;
    color: #bf2155 !important;
}
.jpui.alert.messaging .jpui.close.icon {
    font-size: 1.42857143em;
}
.jpui.alert.messaging .toggleDiv {
    display: none;
}
.jpui.alert.primary > .icon {
    margin-left: 1px;
}
.jpui.background.image {
    height: 100%;
    width: 100%;
    padding: 0;
    margin: 0;
    background-repeat: no-repeat;
    background-position: center center;
    -webkit-background-size: cover;
    -moz-background-size: cover;
    -o-background-size: cover;
    background-size: cover;
}
.jpui.background.image.blurred {
    overflow: hidden;
    -webkit-filter: blur(5px);
    filter: blur(5px);
    filter: progid:DXImageTransform.Microsoft.Blur(PixelRadius='5');
}
.logon .jpui.checkbox input[type="checkbox"] {
    position: absolute !important;
    clip: rect(1px 1px 1px 1px);
    /* IE6, IE7 */
    clip: rect(1px, 1px, 1px, 1px);
    padding: 0 !important;
    border: 0 !important;
    height: 1px !important;
    width: 1px !important;
    overflow: hidden;
}
.logon .jpui.checkbox input[type="checkbox"]:focus + label div {
    outline: 1px dashed #959595;
}
.logon .jpui.checkbox input[type="checkbox"] + label {
    cursor: pointer;
}
.logon .jpui.checkbox input[type="checkbox"] + label div {
    width: 20px;
    height: 20px;
    padding: 1px;
    line-height: 12px;
    border: 1px solid #959595;
    border-radius: 3px;
    display: inline-block;
    position: relative;
    top: 2px;
    background-color: #fff;
}
.logon .jpui.checkbox input[type="checkbox"] + label div .icon {
    font-size: 17px;
    bottom: 0;
    left: 1px;
    display: none;
    color: white;
    position: absolute;
}
.logon .jpui.checkbox input[type="checkbox"]:checked + label div {
    background: #0b6efd;
    border: 1px solid #0b6efd;
}
.logon .jpui.checkbox input[type="checkbox"]:checked + label div .icon {
    display: inline;
}
.logon .jpui.checkbox input[type="checkbox"]:disabled + label div {
    border: 1px solid #959595;
    background: white;
}
.logon .jpui.checkbox input[type="checkbox"]:disabled + label div .icon {
    display: inline;
    color: #959595;
}
.logon .jpui.checkbox input[type="checkbox"]:disabled:not(:checked) + label div .icon {
    display: none;
}
.logon .jpui.checkbox.error input[type="checkbox"] + label div {
    border: 2px solid #bf2155;
    background: white;
}
.logon .jpui.checkbox.error input[type="checkbox"] + label .checkbox-label {
    font-weight: 600;
    color: #bf2155;
}
.logon .jpui.checkbox.error input[type="checkbox"]:checked + label div {
    background: #bf2155;
    border: 2px solid #bf2155;
}
.logon .jpui.checkbox.error input[type="checkbox"]:checked + label div .icon {
    display: inline;
    left: 0px;
}
.logon .jpui.checkbox .checkbox-label {
    margin-right: 5px;
    position: relative;
    bottom: 2px;
}
*:focus {
    outline: dashed 1px #717171;
}
h1:focus {
    outline: none;
}
a:focus {
    outline: dashed 1px #717171;
}
.jpui.background.image {
    background-color: #003c69 !important;
    background-image: -webkit-linear-gradient(top, rgba(0, 60, 105, 0.4), rgba(0, 60, 105, 0.8));
    background-image: -moz-linear-gradient(top, rgba(0, 60, 105, 0.4), rgba(0, 60, 105, 0.8));
    background-image: -o-linear-gradient(top, rgba(0, 60, 105, 0.4), rgba(0, 60, 105, 0.8));
    background-image: linear-gradient(to bottom, rgba(0, 60, 105, 0.4), rgba(0, 60, 105, 0.8));
}
.jpui.background.image.blurred {
    -webkit-filter: blur(5px);
    filter: blur(5px);
    filter: progid:DXImageTransform.Microsoft.Blur(PixelRadius='5');
}
.mfa .jpui.radiobutton {
    position: relative;
    padding: .25em 0;
}
.mfa .jpui.radiobutton input[type="radio"] {
    position: absolute !important;
}
.mfa .jpui.radiobutton input[type="radio"] + label {
    position: relative;
    display: block;
    padding-left: 30px;
    cursor: pointer;
}
.mfa .jpui.radiobutton input[type="radio"] + label:before {
    display: inline-block;
    position: absolute;
    content: "";
    top: 0;
    left: 0;
    width: 20px;
    height: 20px;
    border-radius: 50%;
    border: 1px solid #959595;
    box-shadow: 0 0 2px 0px rgba(102, 102, 102, 0.3);
    vertical-align: middle;
}
.mfa .jpui.radiobutton input[type="radio"] + label:after {
    display: inline-block;
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    margin-top: 5px;
    margin-left: 5px;
    box-shadow: 0 0 0 1px #959595;
}
.mfa .jpui.radiobutton input[type="radio"]:checked + label:after {
    background: #0b6efd;
    outline: 1px solid transparent;
}
.mfa .jpui.label {
    background: none;
    text-transform: none;
    display: inline-block;
    vertical-align: middle;
    padding: 0;
    border: none;
    margin: 0;
    font-size: 14px;
    color: #414042;
}
@media only screen and (min-width: 768px) {
    .mfa .jpui.label {
        line-height: 3.42857143em;
        white-space: nowrap;
    }
}
.mfa .jpui.input {
    font-size: 1.14285714em;
    border: 1px solid #959595;
    border-radius: 0;
    background: #f9f6f3;
    margin: 6px 0;
    padding: 0.5em 1.14285714em;
    height: auto;
}
.mfa .jpui.input:disabled {
    background: #bcbcbc;
}
.mfa .jpui.tooltip .jpui.body {
    padding: .5em .8em;
}
.mfa .jpui.select {
    margin-bottom: 1.6em;
}
.mfa .jpui.select select {
    /* targets chrome, safari, & IE */
    /* prefix that specifically targets FF */
    /* -ms-expand is IE10/11 solution */
}
@media screen {
    .mfa .jpui.select select {
        -webkit-appearance: none;
        -moz-appearance: none;
        text-indent: 0.01px;
        text-overflow: '';
        z-index: 1;
        width: 100%;
        background: white;
        border: 1px solid #cccccc;
        border-radius: 0;
        padding: .5em;
        padding-right: 2.5em;
    }
}
@-moz-document url-prefix() {
    select {
        -moz-appearance: none;
        border: 1px solid #cccccc;
        height: 40px;
        width: 500px;
        padding: 6px 12px;
    }
    .selectwrap {
        position: relative;
    }
    .selectwrap:after {
        content: "";
        text-align: center;
        line-height: 32px;
        position: absolute;
        width: 32px;
        height: 38px;
        background: #fff;
        right: 1px;
        top: 1px;
        pointer-events: none;
    }
}
.mfa .jpui.select select:-moz-focusring {
    color: transparent;
    text-shadow: 0 0 0 #0D5885;
}
.mfa .jpui.select select::-ms-expand {
    display: none;
}
.mfa .jpui.select .wrap {
    position: relative;
    display: inline-table;
    vertical-align: middle;
    width: 100%;
}
.mfa .jpui.select .wrap .input-icon {
    position: absolute;
    top: 0;
    width: auto;
    font-size: 1em;
    padding: 0.5em .75em;
}
.mfa .jpui.select .wrap .input {
    display: inline-block;
}
.mfa .jpui.select .wrap.left .input-icon {
    left: 0;
    padding: 0.91em .75em;
}
.mfa .jpui.select .wrap.left .input {
    padding-left: 1.75em;
}
.mfa .jpui.select .wrap.right .input-icon {
    right: 0;
    width: auto;
    padding: 0.91em .75em;
}
.mfa .jpui.select .wrap.right .input {
    padding-right: 2.275em;
}
.mfa .jpui.select .wrap span {
    pointer-events: none;
}
.mfa .jpui.select .wrap.right span {
    right: 1px;
    top: 1px;
    height: 38px;
    background: transparent;
}
.mfa .jpui.select .icon {
    position: relative;
    top: 3px;
}
@media only screen and (min-width: 768px) {
    .mfa .jpui.select {
        margin-bottom: 5px;
    }
}
.mfa .jpui.select .wrap.right span {
    position: absolute;
    top: 0;
    padding: .4em .75em;
}
.mfa .icon.tooltip {
    background: #929292;
    color: #fff;
}
.jpui.icon.equal-housing-lender:after {
    content: "\e605";
}
.jpui.icon.exclamation-color:after {
    content: "\f115";
}
#sessionTimeoutModal .jpui.modal,
#serviceErrorModal .jpui.modal {
    display: block !important;
    margin: 0 !important;
    padding-top: 0 !important;
    overflow: auto !important;
    font-family: 'Open Sans', sans-serif;
    text-align: justify;
    opacity: 1;
    background: rgba(255, 255, 255, 0.96);
}
#sessionTimeoutModal .jpui.modal.hidden,
#serviceErrorModal .jpui.modal.hidden {
    display: none !important;
}
#sessionTimeoutModal .jpui.modal.improved[aria-hidden="true"],
#serviceErrorModal .jpui.modal.improved[aria-hidden="true"] {
    opacity: 0;
    visibility: hidden;
}
#sessionTimeoutModal .jpui.modal.improved[aria-hidden="false"],
#serviceErrorModal .jpui.modal.improved[aria-hidden="false"] {
    opacity: 1;
    visibility: visible;
}
#sessionTimeoutModal .jpui.modal .modal-body,
#serviceErrorModal .jpui.modal .modal-body {
    position: relative;
    padding-top: 0;
}
@media only screen and (min-width: 768px) {
    #sessionTimeoutModal .jpui.modal .modal-body,
    #serviceErrorModal .jpui.modal .modal-body {
        padding-top: 15%;
    }
}
#sessionTimeoutModal .jpui.modal .modal-body.overflow-content,
#serviceErrorModal .jpui.modal .modal-body.overflow-content {
    top: auto;
    -webkit-transform: translateY(0);
    -ms-transform: translateY(0);
    transform: translateY(0);
}
#sessionTimeoutModal .jpui.modal .modal-body p,
#serviceErrorModal .jpui.modal .modal-body p {
    font-size: 1em;
    margin-bottom: 1.5em;
    color: #414042;
}
#sessionTimeoutModal .jpui.modal .modal-body a,
#serviceErrorModal .jpui.modal .modal-body a {
    color: #126BC5;
}
#sessionTimeoutModal .jpui.modal .modal-body ul,
#serviceErrorModal .jpui.modal .modal-body ul {
    line-height: 1.6em;
}
#sessionTimeoutModal .jpui.modal .modal-body h1,
#serviceErrorModal .jpui.modal .modal-body h1 {
    font-weight: 200;
    color: #666666;
    margin-bottom: 0.57142857em;
    font-size: 1.71428571em;
}
@media only screen and (min-width: 768px) {
    #sessionTimeoutModal .jpui.modal .modal-body h1,
    #serviceErrorModal .jpui.modal .modal-body h1 {
        font-size: 1.85714286em;
    }
}
@media only screen and (min-width: 1200px) {
    #sessionTimeoutModal .jpui.modal .modal-body h1,
    #serviceErrorModal .jpui.modal .modal-body h1 {
        font-size: 2.28571429em;
    }
}
#sessionTimeoutModal .jpui.modal .single-button,
#serviceErrorModal .jpui.modal .single-button {
    text-align: center;
}
#sessionTimeoutModal .jpui.modal a.close,
#serviceErrorModal .jpui.modal a.close,
#sessionTimeoutModal .jpui.modal button.close,
#serviceErrorModal .jpui.modal button.close {
    text-decoration: none;
    color: #4D4D4D;
    font-size: 2em;
    position: absolute;
    top: 0;
    right: 0;
    z-index: 800;
    border: none;
}
#sessionTimeoutModal .jpui.modal .jpui.close.icon,
#serviceErrorModal .jpui.modal .jpui.close.icon {
    text-decoration: none;
}
#sessionTimeoutModal .jpui.modal .info.button,
#serviceErrorModal .jpui.modal .info.button {
    background: #0b6efd !important;
}
#sessionTimeoutModal .jpui.modal .info.button:hover,
#serviceErrorModal .jpui.modal .info.button:hover {
    background: #004c96 !important;
}
#sessionTimeoutModal .jpui.modal .single-button,
#serviceErrorModal .jpui.modal .single-button {
    text-align: center;
}
#sessionTimeoutModal .jpui.modal .accessible-text,
#serviceErrorModal .jpui.modal .accessible-text {
    position: absolute !important;
    clip: rect(1px 1px 1px 1px);
    /* IE6, IE7 */
    clip: rect(1px, 1px, 1px, 1px);
    padding: 0 !important;
    border: 0 !important;
    height: 1px !important;
    width: 1px !important;
    overflow: hidden;
}
@media all and (-ms-high-contrast: none), (-ms-high-contrast: active) {
    _:-ms-fullscreen .jpui.primary.link:focus,
    :root .jpui.primary.link:focus {
        outline: 1px #126bc5 dotted !important;
    }
}

/*! normalize.css v3.0.1 | MIT License | git.io/normalize */.jpui.documentviewer .document dfn,dfn{font-style:italic}img,legend{border:0}legend,td,th{padding:0}#allasso .labels[data-arrowposition="100"]:before,.col-xs-push-12{left:100%}.H1D,.H1L{letter-spacing:0;text-decoration:none}.jpui.documentviewer .document html,html{-ms-text-size-adjust:100%;-webkit-text-size-adjust:100%}*{-moz-box-sizing:border-box;box-sizing:border-box}body{margin:0}article,aside,details,figcaption,figure,footer,header,hgroup,main,nav,section,summary{display:block}audio,canvas,progress,video{display:inline-block;vertical-align:baseline}audio:not([controls]){display:none;height:0}[hidden],template{display:none}a{background:0 0}a:active,a:hover{outline:0}abbr[title]{border-bottom:1px dotted}b,optgroup,strong{font-weight:700}h1{font-size:2em;margin:.67em 0}mark{background:#ff0;color:#000}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sup{top:-.5em}sub{bottom:-.25em}svg:not(:root){overflow:hidden}figure{margin:1em 40px}hr{-moz-box-sizing:content-box;box-sizing:content-box;height:0}pre,textarea{overflow:auto}code,kbd,pre,samp{font-family:monospace,monospace;font-size:1em}button,input,optgroup,select,textarea{color:inherit;font:inherit;margin:0}#allasso .opensans.italic,#allasso .opensans.regular,html{font-weight:400}#allasso .opensans.italic,#allasso .opensans.light,#allasso .opensans.regular,#allasso .opensans.semi.bold{font-family:"Open Sans","Helvetica Neue",Helvetica,Arial,sans-serif}button{overflow:visible}button,select{text-transform:none}button,html input[type=button],input[type=reset],input[type=submit]{-webkit-appearance:button;cursor:pointer}button[disabled],html input[disabled]{cursor:default}button::-moz-focus-inner,input::-moz-focus-inner{border:0;padding:0}input{line-height:normal}input[type=checkbox],input[type=radio]{-moz-box-sizing:border-box;box-sizing:border-box;padding:0}input[type=number]::-webkit-inner-spin-button,input[type=number]::-webkit-outer-spin-button{height:auto}input[type=search]{-webkit-appearance:textfield;-moz-box-sizing:content-box;box-sizing:content-box}input[type=search]::-webkit-search-cancel-button,input[type=search]::-webkit-search-decoration{-webkit-appearance:none}fieldset{border:1px solid silver;margin:0 2px;padding:.35em .625em .75em}.container,.container-fluid{margin-right:auto;margin-left:auto}table{border-collapse:collapse;border-spacing:0}@font-face{font-family:"Open Sans";font-style:"normal";font-weight:400;font-family:"Open Sans";src:url(fonts/opensans-regular.eot);src:url(fonts/opensans-regular.eot?#iefix) format('embedded-opentype'),url(fonts/opensans-regular.woff) format('woff'),url(fonts/opensans-regular.ttf) format('truetype'),url('fonts/opensans-regular.svg#Open Sans') format('svg');font-weight:"normal";font-style:"normal"}@font-face{font-family:"Open Sans";font-style:"italic";font-weight:400;font-family:"Open Sans";src:url(fonts/opensans-light.eot);src:url(fonts/opensans-light.eot?#iefix) format('embedded-opentype'),url(fonts/opensans-light.woff) format('woff'),url(fonts/opensans-light.ttf) format('truetype'),url('fonts/opensans-light.svg#Open Sans') format('svg');font-weight:"normal";font-style:"normal"}#allasso .opensans.semi.bold{font-weight:600}@font-face{font-family:"Open Sans";font-style:"normal";font-weight:600;font-family:"Open Sans";src:url(fonts/opensans-semibold.eot);src:url(fonts/opensans-semibold.eot?#iefix) format('embedded-opentype'),url(fonts/opensans-semibold.woff) format('woff'),url(fonts/opensans-semibold.ttf) format('truetype'),url('fonts/opensans-semibold.svg#Open Sans') format('svg');font-weight:"normal";font-style:"normal"}#allasso .opensans.light{font-weight:300}@font-face{font-family:"Open Sans";font-style:"normal";font-weight:300;font-family:"Open Sans";src:url(fonts/opensans-light.eot);src:url(fonts/opensans-light.eot?#iefix) format('embedded-opentype'),url(fonts/opensans-light.woff) format('woff'),url(fonts/opensans-light.ttf) format('truetype'),url('fonts/opensans-light.svg#Open Sans') format('svg');font-weight:"normal";font-style:"normal"}.container-fluid:after,.container-fluid:before,.row:after,.row:before{display:table;content:" "}.container-fluid:after,.container:after,.row:after{clear:both}.show-grid [class^=col-]{padding:6px;background-color:rgba(22,149,244,.05);border:6px solid rgba(22,149,244,.1)}.container,.container-fluid{padding-left:12px;padding-right:12px}.header{font-family:inherit;font-weight:500;line-height:1.1;color:#666}#allasso .button,.jpui.button{-moz-appearance:none;font-family:'Open Sans','Helvetica Neue',Helvetica,Arial,sans-serif;cursor:pointer;-webkit-transition:background-color .4s ease;-webkit-appearance:none}.header.inverted{color:#fff}.header.lg,.header.md,.header.sm{margin-top:20px;margin-bottom:10px}.header.lg{font-size:2rem}@media (min-width:768px){.header.lg{font-size:1.5rem}}@media (min-width:992px){.header.lg{font-size:1.625rem}}@media (min-width:1200px){.header.lg{font-size:2rem}}.header.md{font-size:1.5rem}@media (min-width:768px){.header.md{font-size:1.25rem}}@media (min-width:992px){.header.md{font-size:1.5rem}}@media (min-width:1200px){.header.md{font-size:1.75rem}}.header.sm{font-size:1.2rem}@media (min-width:768px){.header.sm{font-size:1.125rem}}@media (min-width:992px){.header.sm{font-size:1.25rem}}@media (min-width:1200px){.header.sm{font-size:1.5rem}}.header.xs{font-size:1rem}@media (min-width:768px){.header.xs{font-size:.875rem}}@media (min-width:992px){.header.xs{font-size:1rem}}h2.step{font-weight:100}@media (min-width:768px){h2.step{margin-top:24px;margin-bottom:24px}}@media (min-width:1200px){.header.xs{font-size:1.125rem}h2.step{margin-top:48px;margin-bottom:40px}}@media (min-width:768px){h2.step.dropdown{margin-top:16px;margin-bottom:16px}}p{font-size:.6em}strong{font-weight:600}.pl-mod-example .grid .column{background-color:rgba(86,61,124,.2)}@media (min-width:768px){.container{width:744px}}@media (min-width:992px){.container{width:964px}}@media (min-width:1200px){h2.step.dropdown{margin-top:24px;margin-bottom:24px}.container{width:1164px}}.container-fluid{max-width:1440px}.row{margin-left:-12px;margin-right:-12px}.col-lg-1,.col-lg-10,.col-lg-11,.col-lg-12,.col-lg-2,.col-lg-3,.col-lg-4,.col-lg-5,.col-lg-6,.col-lg-7,.col-lg-8,.col-lg-9,.col-md-1,.col-md-10,.col-md-11,.col-md-12,.col-md-2,.col-md-3,.col-md-4,.col-md-5,.col-md-6,.col-md-7,.col-md-8,.col-md-9,.col-sm-1,.col-sm-10,.col-sm-11,.col-sm-12,.col-sm-2,.col-sm-3,.col-sm-4,.col-sm-5,.col-sm-6,.col-sm-7,.col-sm-8,.col-sm-9,.col-xs-1,.col-xs-10,.col-xs-11,.col-xs-12,.col-xs-2,.col-xs-3,.col-xs-4,.col-xs-5,.col-xs-6,.col-xs-7,.col-xs-8,.col-xs-9{position:relative;min-height:1px;padding-left:12px;padding-right:12px}.col-xs-1,.col-xs-10,.col-xs-11,.col-xs-12,.col-xs-2,.col-xs-3,.col-xs-4,.col-xs-5,.col-xs-6,.col-xs-7,.col-xs-8,.col-xs-9{float:left}.col-xs-12{width:100%}.col-xs-11{width:91.66666667%}.col-xs-10{width:83.33333333%}.col-xs-9{width:75%}.col-xs-8{width:66.66666667%}.col-xs-7{width:58.33333333%}.col-xs-6{width:50%}.col-xs-5{width:41.66666667%}.col-xs-4{width:33.33333333%}.col-xs-3{width:25%}.col-xs-2{width:16.66666667%}.col-xs-1{width:8.33333333%}.col-xs-pull-12{right:100%}.col-xs-pull-11{right:91.66666667%}.col-xs-pull-10{right:83.33333333%}.col-xs-pull-9{right:75%}.col-xs-pull-8{right:66.66666667%}.col-xs-pull-7{right:58.33333333%}.col-xs-pull-6{right:50%}.col-xs-pull-5{right:41.66666667%}.col-xs-pull-4{right:33.33333333%}.col-xs-pull-3{right:25%}.col-xs-pull-2{right:16.66666667%}.col-xs-pull-1{right:8.33333333%}.col-xs-pull-0{right:auto}.col-xs-push-11{left:91.66666667%}.col-xs-push-10{left:83.33333333%}.col-xs-push-9{left:75%}.col-xs-push-8{left:66.66666667%}.col-xs-push-7{left:58.33333333%}.col-xs-push-6{left:50%}.col-xs-push-5{left:41.66666667%}.col-xs-push-4{left:33.33333333%}.col-xs-push-3{left:25%}.col-xs-push-2{left:16.66666667%}.col-xs-push-1{left:8.33333333%}.col-xs-push-0{left:auto}.col-xs-offset-12{margin-left:100%}.col-xs-offset-11{margin-left:91.66666667%}.col-xs-offset-10{margin-left:83.33333333%}.col-xs-offset-9{margin-left:75%}.col-xs-offset-8{margin-left:66.66666667%}.col-xs-offset-7{margin-left:58.33333333%}.col-xs-offset-6{margin-left:50%}.col-xs-offset-5{margin-left:41.66666667%}.col-xs-offset-4{margin-left:33.33333333%}.col-xs-offset-3{margin-left:25%}.col-xs-offset-2{margin-left:16.66666667%}.col-xs-offset-1{margin-left:8.33333333%}.col-xs-offset-0{margin-left:0}@media (min-width:768px){.col-sm-1,.col-sm-10,.col-sm-11,.col-sm-12,.col-sm-2,.col-sm-3,.col-sm-4,.col-sm-5,.col-sm-6,.col-sm-7,.col-sm-8,.col-sm-9{float:left}.col-sm-12{width:100%}.col-sm-11{width:91.66666667%}.col-sm-10{width:83.33333333%}.col-sm-9{width:75%}.col-sm-8{width:66.66666667%}.col-sm-7{width:58.33333333%}.col-sm-6{width:50%}.col-sm-5{width:41.66666667%}.col-sm-4{width:33.33333333%}.col-sm-3{width:25%}.col-sm-2{width:16.66666667%}.col-sm-1{width:8.33333333%}.col-sm-pull-12{right:100%}.col-sm-pull-11{right:91.66666667%}.col-sm-pull-10{right:83.33333333%}.col-sm-pull-9{right:75%}.col-sm-pull-8{right:66.66666667%}.col-sm-pull-7{right:58.33333333%}.col-sm-pull-6{right:50%}.col-sm-pull-5{right:41.66666667%}.col-sm-pull-4{right:33.33333333%}.col-sm-pull-3{right:25%}.col-sm-pull-2{right:16.66666667%}.col-sm-pull-1{right:8.33333333%}.col-sm-pull-0{right:auto}.col-sm-push-12{left:100%}.col-sm-push-11{left:91.66666667%}.col-sm-push-10{left:83.33333333%}.col-sm-push-9{left:75%}.col-sm-push-8{left:66.66666667%}.col-sm-push-7{left:58.33333333%}.col-sm-push-6{left:50%}.col-sm-push-5{left:41.66666667%}.col-sm-push-4{left:33.33333333%}.col-sm-push-3{left:25%}.col-sm-push-2{left:16.66666667%}.col-sm-push-1{left:8.33333333%}.col-sm-push-0{left:auto}.col-sm-offset-12{margin-left:100%}.col-sm-offset-11{margin-left:91.66666667%}.col-sm-offset-10{margin-left:83.33333333%}.col-sm-offset-9{margin-left:75%}.col-sm-offset-8{margin-left:66.66666667%}.col-sm-offset-7{margin-left:58.33333333%}.col-sm-offset-6{margin-left:50%}.col-sm-offset-5{margin-left:41.66666667%}.col-sm-offset-4{margin-left:33.33333333%}.col-sm-offset-3{margin-left:25%}.col-sm-offset-2{margin-left:16.66666667%}.col-sm-offset-1{margin-left:8.33333333%}.col-sm-offset-0{margin-left:0}}@media (min-width:992px){.col-md-1,.col-md-10,.col-md-11,.col-md-12,.col-md-2,.col-md-3,.col-md-4,.col-md-5,.col-md-6,.col-md-7,.col-md-8,.col-md-9{float:left}.col-md-12{width:100%}.col-md-11{width:91.66666667%}.col-md-10{width:83.33333333%}.col-md-9{width:75%}.col-md-8{width:66.66666667%}.col-md-7{width:58.33333333%}.col-md-6{width:50%}.col-md-5{width:41.66666667%}.col-md-4{width:33.33333333%}.col-md-3{width:25%}.col-md-2{width:16.66666667%}.col-md-1{width:8.33333333%}.col-md-pull-12{right:100%}.col-md-pull-11{right:91.66666667%}.col-md-pull-10{right:83.33333333%}.col-md-pull-9{right:75%}.col-md-pull-8{right:66.66666667%}.col-md-pull-7{right:58.33333333%}.col-md-pull-6{right:50%}.col-md-pull-5{right:41.66666667%}.col-md-pull-4{right:33.33333333%}.col-md-pull-3{right:25%}.col-md-pull-2{right:16.66666667%}.col-md-pull-1{right:8.33333333%}.col-md-pull-0{right:auto}.col-md-push-12{left:100%}.col-md-push-11{left:91.66666667%}.col-md-push-10{left:83.33333333%}.col-md-push-9{left:75%}.col-md-push-8{left:66.66666667%}.col-md-push-7{left:58.33333333%}.col-md-push-6{left:50%}.col-md-push-5{left:41.66666667%}.col-md-push-4{left:33.33333333%}.col-md-push-3{left:25%}.col-md-push-2{left:16.66666667%}.col-md-push-1{left:8.33333333%}.col-md-push-0{left:auto}.col-md-offset-12{margin-left:100%}.col-md-offset-11{margin-left:91.66666667%}.col-md-offset-10{margin-left:83.33333333%}.col-md-offset-9{margin-left:75%}.col-md-offset-8{margin-left:66.66666667%}.col-md-offset-7{margin-left:58.33333333%}.col-md-offset-6{margin-left:50%}.col-md-offset-5{margin-left:41.66666667%}.col-md-offset-4{margin-left:33.33333333%}.col-md-offset-3{margin-left:25%}.col-md-offset-2{margin-left:16.66666667%}.col-md-offset-1{margin-left:8.33333333%}.col-md-offset-0{margin-left:0}}@media (min-width:1200px){.col-lg-1,.col-lg-10,.col-lg-11,.col-lg-12,.col-lg-2,.col-lg-3,.col-lg-4,.col-lg-5,.col-lg-6,.col-lg-7,.col-lg-8,.col-lg-9{float:left}.col-lg-12{width:100%}.col-lg-11{width:91.66666667%}.col-lg-10{width:83.33333333%}.col-lg-9{width:75%}.col-lg-8{width:66.66666667%}.col-lg-7{width:58.33333333%}.col-lg-6{width:50%}.col-lg-5{width:41.66666667%}.col-lg-4{width:33.33333333%}.col-lg-3{width:25%}.col-lg-2{width:16.66666667%}.col-lg-1{width:8.33333333%}.col-lg-pull-12{right:100%}.col-lg-pull-11{right:91.66666667%}.col-lg-pull-10{right:83.33333333%}.col-lg-pull-9{right:75%}.col-lg-pull-8{right:66.66666667%}.col-lg-pull-7{right:58.33333333%}.col-lg-pull-6{right:50%}.col-lg-pull-5{right:41.66666667%}.col-lg-pull-4{right:33.33333333%}.col-lg-pull-3{right:25%}.col-lg-pull-2{right:16.66666667%}.col-lg-pull-1{right:8.33333333%}.col-lg-pull-0{right:auto}.col-lg-push-12{left:100%}.col-lg-push-11{left:91.66666667%}.col-lg-push-10{left:83.33333333%}.col-lg-push-9{left:75%}.col-lg-push-8{left:66.66666667%}.col-lg-push-7{left:58.33333333%}.col-lg-push-6{left:50%}.col-lg-push-5{left:41.66666667%}.col-lg-push-4{left:33.33333333%}.col-lg-push-3{left:25%}.col-lg-push-2{left:16.66666667%}.col-lg-push-1{left:8.33333333%}.col-lg-push-0{left:auto}.col-lg-offset-12{margin-left:100%}.col-lg-offset-11{margin-left:91.66666667%}.col-lg-offset-10{margin-left:83.33333333%}.col-lg-offset-9{margin-left:75%}.col-lg-offset-8{margin-left:66.66666667%}.col-lg-offset-7{margin-left:58.33333333%}.col-lg-offset-6{margin-left:50%}.col-lg-offset-5{margin-left:41.66666667%}.col-lg-offset-4{margin-left:33.33333333%}.col-lg-offset-3{margin-left:25%}.col-lg-offset-2{margin-left:16.66666667%}.col-lg-offset-1{margin-left:8.33333333%}.col-lg-offset-0{margin-left:0}}#allasso .button{font-size:16px;font-weight:400;color:#666;background-color:#ededed;border:none;margin:.5em;border-radius:.3125em;-moz-box-sizing:border-box;box-sizing:border-box;text-align:center;white-space:nowrap;vertical-align:middle;transition:background-color .4s ease;-webkit-padding-before:0;-webkit-padding-end:0;-webkit-padding-after:0;-webkit-padding-start:0}#allasso .button .label{display:inline-block;line-height:40px;margin:0 1.5em}#allasso .button:hover{background-color:#dfe4e8}#allasso .button:active{background-color:#f9f6f3}#allasso .button:disabled{background-color:#8e8e8e;border:none;cursor:default}#allasso .button.onbackground{background-color:#e5e5e5}#allasso .button.primary{background-color:#0b6efd;border:none}#allasso .button.primary:hover{background-color:#007ac0}#allasso .button.primary:active{background-color:#004c96}#allasso .button.primary:disabled{background-color:#8e8e8e;border:none;color:#ccc;cursor:default}#allasso .button.fluid{margin-left:0;margin-right:0;width:100%}#allasso .button.fluid .label{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}#allasso .button.small .label{line-height:32px}html{font-family:'Open Sans',sans-serif}@font-face{font-family:"Open Sans";font-style:"normal";font-weight:400;font-family:"Open Sans";src:url(fonts/opensans-regular.eot);src:url(fonts/opensans-regular.eot?#iefix) format('embedded-opentype'),url(fonts/opensans-regular.woff) format('woff'),url(fonts/opensans-regular.ttf) format('truetype'),url('fonts/opensans-regular.svg#Open Sans') format('svg');font-weight:"normal";font-style:"normal"}.H1D{font-size:1.5rem;font-weight:300;color:#fff}@media screen and (min-width:768px){.H1D{font-size:1.625rem}}.H1L{font-size:1.5rem;font-weight:300;color:#666}.H1P,.H2,.H3{font-weight:300;letter-spacing:0;text-decoration:none;color:#414042}@media screen and (min-width:768px){.H1L{font-size:1.625rem}}.H1P{font-size:1.375rem}.H2{font-size:1.25rem}@media screen and (min-width:768px){.H2{font-size:1.5rem}}.H3{font-size:1.125rem}@media screen and (min-width:768px){.H3{font-size:1.25rem}}.H3L{font-size:1.125rem;font-weight:300;color:#fff;letter-spacing:0;text-decoration:none}.BODY,.H4{color:#414042}@media screen and (min-width:768px){.H3L{font-size:1.25rem}}.H4{font-size:.875rem;font-weight:300;letter-spacing:0;text-decoration:none}.BODY,.BODY2,.BODYDISABLE,.BODYLINK{font-weight:400}@media screen and (min-width:768px){.H4{font-size:1rem}}.BODY,.BODY a,.BODY a:active,.BODY a:hover,.BODY a:visited,.BODY2,.BODYDISABLE,.BODYLABEL,.BODYLINK{letter-spacing:0;text-decoration:none;font-size:.875rem}.BODY a,.BODY a:active,.BODY a:hover,.BODY a:visited{font-weight:400;color:#126bc5}.BODY2{color:#717171}.BODYDISABLE{color:#959595}.BODYLINK{color:#126bc5}.BODYLABEL{font-weight:600;color:#414042}.ACSLABEL{font-size:.75rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}.ACMLABEL{font-size:.875rem;font-weight:600;color:#666;letter-spacing:0;text-decoration:none}.NUMSTR{font-size:1.5rem;font-weight:300;color:#414042;letter-spacing:0;text-decoration:none}@media screen and (min-width:768px){.NUMSTR{font-size:1.125rem;font-weight:400}}.NUMSTRPOS{font-size:1.5rem;font-weight:300;color:#128842;letter-spacing:0;text-decoration:none}@media screen and (min-width:768px){.NUMSTRPOS{font-size:1.125rem;font-weight:400}}.NUMSTR2{font-size:.875rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}.ACTNAME{font-size:1.25rem;font-weight:300;color:#414042;letter-spacing:0;text-decoration:none}.ACTHLINK,.ACTNUM{letter-spacing:0;text-decoration:none;font-weight:400}@media screen and (min-width:768px){.ACTNAME{font-size:1.375rem}}.ACTNUM{font-size:.875rem;color:#717171}.ACTHLINK{font-size:1.125rem;color:#126bc5}.TILETYPE{font-size:.875rem;font-weight:600;color:#666;letter-spacing:0;text-decoration:none}.TILENAME,.TILENUMACTIVE{font-weight:400;letter-spacing:0;text-decoration:none}.TILENAME{font-size:1.125rem;color:#414042}.TILENUMACTIVE{font-size:.875rem;color:#717171}.TILEBNUMACTIVE,.TILEBNUMINACTIVE,.TILEBNUMWHITE{font-weight:300;letter-spacing:0;text-decoration:none}.TILEBNUMACTIVE{font-size:1.875rem;color:#0a4386}@media screen and (min-width:768px){.TILEBNUMACTIVE{font-size:1.5rem}}@media screen and (min-width:992px){.TILEBNUMACTIVE{font-size:1.875rem}}.TILEBNUMINACTIVE{font-size:1.875rem;color:#666}@media screen and (min-width:768px){.TILEBNUMINACTIVE{font-size:1.5rem}}@media screen and (min-width:992px){.TILEBNUMINACTIVE{font-size:1.875rem}}.TILEBNUMWHITE{font-size:1.875rem;color:#fff}.TILESUBTEXT,.TILESUBTEXTWHITE{letter-spacing:0;text-decoration:none;font-weight:400}@media screen and (min-width:768px){.TILEBNUMWHITE{font-size:1.5rem}}@media screen and (min-width:992px){.TILEBNUMWHITE{font-size:1.875rem}}.TILESUBTEXT{font-size:.875rem;color:#666}@media screen and (min-width:768px){.TILESUBTEXT{font-size:.75rem}}@media screen and (min-width:992px){.TILESUBTEXT{font-size:.875rem}}.TILESUBTEXTWHITE{font-size:.875rem;color:#fff}@media screen and (min-width:768px){.TILESUBTEXTWHITE{font-size:.75rem}}@media screen and (min-width:992px){.TILESUBTEXTWHITE{font-size:.875rem}}.UREWARDSINACTIVE{font-size:1.125rem;font-weight:400;color:#666;letter-spacing:0;text-decoration:none}.UREWARDSACTIVE,.UREWARDSSUBTEXT{letter-spacing:0;text-decoration:none;font-weight:400;color:#fff}@media screen and (min-width:768px){.UREWARDSINACTIVE{font-size:.875rem}}@media screen and (min-width:992px){.UREWARDSINACTIVE{font-size:1.125rem}}.UREWARDSACTIVE{font-size:1.125rem}@media screen and (min-width:768px){.UREWARDSACTIVE{font-size:.875rem}}@media screen and (min-width:992px){.UREWARDSACTIVE{font-size:1.125rem}}.UREWARDSSUBTEXT{font-size:.875rem}@media screen and (min-width:768px){.UREWARDSSUBTEXT{font-size:.625rem}}@media screen and (min-width:992px){.UREWARDSSUBTEXT{font-size:.875rem}}.NOTE,.NOTEBOLD,.NOTELINK{font-size:.75rem}.NOTE{font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}.NOTE a,.NOTE a:active,.NOTE a:hover,.NOTE a:visited{font-size:.75rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.NOTEBOLD{font-weight:600;color:#717171;letter-spacing:0;text-decoration:none}.DATA,.NOTELINK{letter-spacing:0;text-decoration:none;font-weight:400}.NOTELINK{color:#126bc5}.DATA{font-size:1rem;color:#414042}.DATA a,.DATA a:active,.DATA a:hover,.DATA a:visited,.DATALINK{font-size:1rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.DATALABELH,.DATALABELV{font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}.DATALABELV{font-size:.875rem}.DATALABELH{font-size:1rem}.DATABOLD,.INPUTFIELD{letter-spacing:0;text-decoration:none;font-size:1rem;color:#414042}.DATABOLD{font-weight:600}.INPUTFIELD{font-weight:400}.INPUTFIELD2{font-size:1rem;font-weight:600;color:#fff;letter-spacing:0;text-decoration:none}.INPUTFIELDDISABLE{font-size:1rem;font-weight:400;color:#bcbcbc;letter-spacing:0;text-decoration:none}.PRIMARYBUTTON{font-size:1rem;font-weight:600;color:#fff;letter-spacing:0;text-decoration:none}.SECONDARYBUTTON{font-size:1rem;font-weight:400;color:#666;letter-spacing:0;text-decoration:none}.DISABLEBUTTON{font-size:1rem;font-weight:600;color:#ccc;letter-spacing:0;text-decoration:none}.EH1{font-size:1.125rem;font-weight:400;color:#bf2155;letter-spacing:0;text-decoration:none}@media screen and (min-width:768px){.EH1{font-size:1.25rem;font-weight:300}}.EH1D,.EH2,.ETEXT{font-weight:400}.EH1D{font-size:1.125rem;color:#fff;letter-spacing:0;text-decoration:none}@media screen and (min-width:768px){.EH1D{font-size:1.25rem}}.EH2{font-size:.875rem;color:#717171;letter-spacing:0;text-decoration:none}.EH2 a,.EH2 a:active,.EH2 a:hover,.EH2 a:visited,.EH2LINK{font-size:.875rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.ETEXT,.ETEXTBOLD{font-size:.875rem;color:#fff;letter-spacing:0;text-decoration:none}.ETEXTBOLD{font-weight:600}.CH1,.EDATALABELH,.EDATALABELV{font-weight:400;letter-spacing:0;text-decoration:none}.EDATALABELV{font-size:.875rem;color:#bf2155}.EDATALABELH{font-size:1rem;color:#bf2155}.CH1{font-size:1.125rem;color:#414042}@media screen and (min-width:768px){.CH1{font-size:1.25rem;font-weight:300}}.CH2,.CH2 a,.CH2 a:active,.CH2 a:hover,.CH2 a:visited,.CH2LINK{font-weight:400;letter-spacing:0;text-decoration:none;font-size:.875rem}.CH2{color:#717171}.CH2 a,.CH2 a:active,.CH2 a:hover,.CH2 a:visited,.CH2LINK{color:#126bc5}.SIDE{font-size:1rem;font-weight:400;color:#fff;letter-spacing:0;text-decoration:none}.CLASSIC,.SIDEH1{font-size:.75rem;letter-spacing:0;text-decoration:none}.SIDEH1{font-weight:400;color:#ccc}.CLASSIC{font-weight:600;color:#fff}.CLASSIC a,.CLASSIC a:active,.CLASSIC a:hover,.CLASSIC a:visited,.CLASSICBODY,.CLASSICLINK{letter-spacing:0;text-decoration:none;font-weight:400;color:#414042}.CLASSIC a,.CLASSIC a:active,.CLASSIC a:hover,.CLASSIC a:visited{font-size:1rem}@media screen and (min-width:768px){.CLASSIC{font-size:1rem}}.CLASSICBODY{font-size:1.125rem}.CLASSICLINK{font-size:1rem}.CGREETING,.CMSSG{font-weight:300;color:#fff}.CGREETING{font-size:1.5rem;letter-spacing:0;text-decoration:none}@media screen and (min-width:768px){.CGREETING{font-size:1.75rem}}@media screen and (min-width:992px){.CGREETING{font-size:1.875rem}}.CDINPUTFIELD,.CMSSG{font-size:1rem;letter-spacing:0;text-decoration:none}.CDINPUTFIELD,.CSEARCHDARK{color:#414042;font-weight:400}.CDBODY,.CDLINK,.CSEARCHDARK,.CSEARCHDARKBOLD{font-size:.875rem;letter-spacing:0;text-decoration:none}.CSEARCHDARKBOLD{font-weight:600;color:#414042}.CDBODY,.CDCH,.CDLINK{font-weight:400}.CDBODY{color:#fff}.CDLINK{color:#6cc7ff}.CDCH,.CDTABON{color:#fff;letter-spacing:0;text-decoration:none}.CDCH{font-size:1rem}.CDTABOFF,.CDTABON{font-size:.875rem}.CDTABON{font-weight:600}.CALERT,.CDH1,.CDTABOFF{letter-spacing:0;text-decoration:none;font-weight:400;color:#fff}.CDH1{font-size:1.25rem}@media screen and (min-width:768px){.CDH1{font-size:1.375rem;font-weight:300}}.CALERT{font-size:.625rem}.FRONTLINKS,.LOGININPUT{font-size:1.125rem;font-weight:400}.LOGININPUT{color:#414042;letter-spacing:0;text-decoration:none}.EXPLICITAD,.FRONTLINKS{letter-spacing:0;text-decoration:none;color:#fff}.EXPLICITAD{font-size:1.5rem;font-weight:700}#allasso .iconwrap span{position:absolute!important;clip:rect(1px 1px 1px 1px);clip:rect(1px,1px,1px,1px);padding:0!important;border:0!important;height:1px!important;width:1px!important;overflow:hidden}#allasso .iconwrap span:focus i{outline:#717171 dashed 1px}#allasso .labels{display:inline-block;margin:-.25em .25em 0;background-color:#ededed;border:1px solid #ededed;padding:.5em .8em;color:rgba(0,0,0,.65);font-weight:400;border-radius:.325em;-ms-box-sizing:border-box;box-sizing:border-box;-webkit-transition:background .1s linear;transition:background .1s linear;font-size:.8125rem}#allasso .labels,.jpui.button{vertical-align:middle;-moz-box-sizing:border-box}#allasso .labels.pointing.up:before,#allasso .labels.pointing:before{top:-.4em;border-left-width:1px;border-left-style:solid;border-top-width:1px;border-top-style:solid}#allasso .labels[data-arrowposition="99"]:before{left:99%}#allasso .labels[data-arrowposition="98"]:before{left:98%}#allasso .labels[data-arrowposition="97"]:before{left:97%}#allasso .labels[data-arrowposition="96"]:before{left:96%}#allasso .labels[data-arrowposition="95"]:before{left:95%}#allasso .labels[data-arrowposition="94"]:before{left:94%}#allasso .labels[data-arrowposition="93"]:before{left:93%}#allasso .labels[data-arrowposition="92"]:before{left:92%}#allasso .labels[data-arrowposition="91"]:before{left:91%}#allasso .labels[data-arrowposition="90"]:before{left:90%}#allasso .labels[data-arrowposition="89"]:before{left:89%}#allasso .labels[data-arrowposition="88"]:before{left:88%}#allasso .labels[data-arrowposition="87"]:before{left:87%}#allasso .labels[data-arrowposition="86"]:before{left:86%}#allasso .labels[data-arrowposition="85"]:before{left:85%}#allasso .labels[data-arrowposition="84"]:before{left:84%}#allasso .labels[data-arrowposition="83"]:before{left:83%}#allasso .labels[data-arrowposition="82"]:before{left:82%}#allasso .labels[data-arrowposition="81"]:before{left:81%}#allasso .labels[data-arrowposition="80"]:before{left:80%}#allasso .labels[data-arrowposition="79"]:before{left:79%}#allasso .labels[data-arrowposition="78"]:before{left:78%}#allasso .labels[data-arrowposition="77"]:before{left:77%}#allasso .labels[data-arrowposition="76"]:before{left:76%}#allasso .labels[data-arrowposition="75"]:before{left:75%}#allasso .labels[data-arrowposition="74"]:before{left:74%}#allasso .labels[data-arrowposition="73"]:before{left:73%}#allasso .labels[data-arrowposition="72"]:before{left:72%}#allasso .labels[data-arrowposition="71"]:before{left:71%}#allasso .labels[data-arrowposition="70"]:before{left:70%}#allasso .labels[data-arrowposition="69"]:before{left:69%}#allasso .labels[data-arrowposition="68"]:before{left:68%}#allasso .labels[data-arrowposition="67"]:before{left:67%}#allasso .labels[data-arrowposition="66"]:before{left:66%}#allasso .labels[data-arrowposition="65"]:before{left:65%}#allasso .labels[data-arrowposition="64"]:before{left:64%}#allasso .labels[data-arrowposition="63"]:before{left:63%}#allasso .labels[data-arrowposition="62"]:before{left:62%}#allasso .labels[data-arrowposition="61"]:before{left:61%}#allasso .labels[data-arrowposition="60"]:before{left:60%}#allasso .labels[data-arrowposition="59"]:before{left:59%}#allasso .labels[data-arrowposition="58"]:before{left:58%}#allasso .labels[data-arrowposition="57"]:before{left:57%}#allasso .labels[data-arrowposition="56"]:before{left:56%}#allasso .labels[data-arrowposition="55"]:before{left:55%}#allasso .labels[data-arrowposition="54"]:before{left:54%}#allasso .labels[data-arrowposition="53"]:before{left:53%}#allasso .labels[data-arrowposition="52"]:before{left:52%}#allasso .labels[data-arrowposition="51"]:before{left:51%}#allasso .labels[data-arrowposition="50"]:before{left:50%}#allasso .labels[data-arrowposition="49"]:before{left:49%}#allasso .labels[data-arrowposition="48"]:before{left:48%}#allasso .labels[data-arrowposition="47"]:before{left:47%}#allasso .labels[data-arrowposition="46"]:before{left:46%}#allasso .labels[data-arrowposition="45"]:before{left:45%}#allasso .labels[data-arrowposition="44"]:before{left:44%}#allasso .labels[data-arrowposition="43"]:before{left:43%}#allasso .labels[data-arrowposition="42"]:before{left:42%}#allasso .labels[data-arrowposition="41"]:before{left:41%}#allasso .labels[data-arrowposition="40"]:before{left:40%}#allasso .labels[data-arrowposition="39"]:before{left:39%}#allasso .labels[data-arrowposition="38"]:before{left:38%}#allasso .labels[data-arrowposition="37"]:before{left:37%}#allasso .labels[data-arrowposition="36"]:before{left:36%}#allasso .labels[data-arrowposition="35"]:before{left:35%}#allasso .labels[data-arrowposition="34"]:before{left:34%}#allasso .labels[data-arrowposition="33"]:before{left:33%}#allasso .labels[data-arrowposition="32"]:before{left:32%}#allasso .labels[data-arrowposition="31"]:before{left:31%}#allasso .labels[data-arrowposition="30"]:before{left:30%}#allasso .labels[data-arrowposition="29"]:before{left:29%}#allasso .labels[data-arrowposition="28"]:before{left:28%}#allasso .labels[data-arrowposition="27"]:before{left:27%}#allasso .labels[data-arrowposition="26"]:before{left:26%}#allasso .labels[data-arrowposition="25"]:before{left:25%}#allasso .labels[data-arrowposition="24"]:before{left:24%}#allasso .labels[data-arrowposition="23"]:before{left:23%}#allasso .labels[data-arrowposition="22"]:before{left:22%}#allasso .labels[data-arrowposition="21"]:before{left:21%}#allasso .labels[data-arrowposition="20"]:before{left:20%}#allasso .labels[data-arrowposition="19"]:before{left:19%}#allasso .labels[data-arrowposition="18"]:before{left:18%}#allasso .labels[data-arrowposition="17"]:before{left:17%}#allasso .labels[data-arrowposition="16"]:before{left:16%}#allasso .labels[data-arrowposition="15"]:before{left:15%}#allasso .labels[data-arrowposition="14"]:before{left:14%}#allasso .labels[data-arrowposition="13"]:before{left:13%}#allasso .labels[data-arrowposition="12"]:before{left:12%}#allasso .labels[data-arrowposition="11"]:before{left:11%}#allasso .labels[data-arrowposition="10"]:before{left:10%}#allasso .labels[data-arrowposition="9"]:before{left:9%}#allasso .labels[data-arrowposition="8"]:before{left:8%}#allasso .labels[data-arrowposition="7"]:before{left:7%}#allasso .labels[data-arrowposition="6"]:before{left:6%}#allasso .labels[data-arrowposition="5"]:before{left:5%}#allasso .labels[data-arrowposition="4"]:before{left:4%}#allasso .labels[data-arrowposition="3"]:before{left:3%}#allasso .labels[data-arrowposition="2"]:before{left:2%}#allasso .labels[data-arrowposition="1"]:before{left:1%}#allasso .labels:first-child{margin-left:0}#allasso .labels:last-child{margin-right:0}#allasso .labels a{cursor:pointer;color:inherit;opacity:.8;-webkit-transition:.2s opacity ease;transition:.2s opacity ease}#allasso .labels a:hover{opacity:1}#allasso .labels .detail{display:inline-block;margin-left:.5em;font-weight:700;opacity:.8}#allasso .labels .icon{width:auto}#allasso .labels.disabled{opacity:.5}#allasso .labels.visible{display:inline-block!important}#allasso .labels.hidden{display:none!important}#allasso .labels.pointing{position:relative}#allasso .labels.pointing.attached{position:absolute}#allasso .labels.pointing:before{position:absolute;content:"";width:.6em;height:.6em;background-image:none;-webkit-transform:rotate(45deg);-ms-transform:rotate(45deg);transform:rotate(45deg);z-index:2;-webkit-transition:background .1s linear;transition:background .1s linear;background-color:#ededed;border-color:#ededed;margin-left:-.3em}#allasso .labels.pointing.up{margin-top:1em}#allasso .labels.pointing.up:before{margin-left:-.3em}#allasso .labels.pointing.down{margin-top:0;margin-bottom:1em}#allasso .labels.pointing.down.noborder{border-radius:0}#allasso .labels.pointing.down:before{margin-left:-.3em;top:auto;right:auto;bottom:-.4em;border-right-style:solid;border-bottom-style:solid;border-width:0 1px 1px 0}#allasso .labels.info{color:#FFF!important;background-color:#126bc5!important;border:1px solid #126bc5!important}#allasso .labels.info:before{background-color:#126bc5!important;border-color:#126bc5!important}#allasso .labels.info.inverted{border:1px solid #126bc5!important;color:#126bc5!important;background-color:#FFF!important}#allasso .labels.success{color:#FFF!important;background-color:#128842!important}#allasso .labels.success:before{background-color:#128842!important;border-color:#128842!important}#allasso .labels.success.inverted{border:1px solid #128842!important;color:#128842!important;background-color:#FFF!important}#allasso .labels.warning{color:#FFF!important;background-color:#af4317!important}#allasso .labels.warning:before{background-color:#af4317!important;border-color:#af4317!important}#allasso .labels.warning.inverted{border:1px solid #af4317!important;color:#af4317!important;background-color:#FFF!important}#allasso .labels.error{color:#FFF!important;background-color:#bf2155!important}#allasso .labels.error:before{background-color:#bf2155!important;border-color:#bf2155!important}#allasso .labels.error.inverted,#allasso .labels.error.inverted:before{background-color:#FFF!important}#allasso .labels.error.inverted{border:1px solid #bf2155!important;color:#bf2155!important}#allasso .labels.floating{position:absolute;z-index:100;top:-1em;left:100%;margin:0 0 0 -1.5em!important}#allasso .labels.floating.left{top:inherit;left:inherit;margin-left:15px!important;margin-top:-15px!important;padding:10px 24px 10px 10px}#allasso .labels.small{font-size:.75rem}#allasso .labels.large{font-size:.875rem}#allasso .labels.x-large{font-size:1rem}.show-xs{display:inherit!important}.hide-xs{display:none!important}@media (min-width:768px){.show-sm{display:inherit!important}.hide-sm{display:none!important}}@media (min-width:992px){.show-md{display:inherit!important}.hide-md{display:none!important}}@media (min-width:0px) and (max-width:767px){.clear-left-xs{clear:left}}@media (min-width:1200px){.show-lg{display:inherit!important}.hide-lg{display:none!important}.clear-left-lg{clear:left}}@media (max-width:767px){.full-width-xs{display:block!important;float:none;width:100%;margin-left:0;margin-right:0}}@media (min-width:768px) and (max-width:991px){.clear-left-sm{clear:left}.full-width-sm{display:block!important;float:none;width:100%;margin-left:0;margin-right:0}}@media (min-width:992px) and (max-width:1199px){.clear-left-md{clear:left}.full-width-md{display:block!important;float:none;width:100%;margin-left:0;margin-right:0}}@media (min-width:1200px){.full-width-lg{display:block!important;float:none;width:100%;margin-left:0;margin-right:0}}#allasso .uppercase{text-transform:uppercase}#allasso .lowercase{text-transform:lowercase}#allasso .capitalize{text-transform:capitalize}#allasso .right.align{float:right}#allasso .small{font-size:.5em!important}#allasso .medium{font-size:1em!important}#allasso .large{font-size:1.5em!important}#allasso .xlarge{font-size:2em!important}#allasso .blurred{filter:progid:DXImageTransform.Microsoft.Blur(PixelRadius='5')}#allasso .blurred,.util.blurred{-webkit-filter:blur(5px);-moz-filter:blur(5px);-o-filter:blur(5px);-ms-filter:blur(5px)}#allasso .clearfix:after,#allasso .clearfix:before,#allasso .container-fluid:after,#allasso .container-fluid:before,#allasso .container:after,#allasso .container:before,#allasso .row:after,#allasso .row:before{content:"";display:table}#allasso .clearfix:after,#allasso .container-fluid:after,#allasso .container:after,#allasso .row:after{clear:both}@font-face{font-family:'Open Sans';font-style:normal;font-weight:300;src:local('Open Sans Light'),local('OpenSans-Light'),url(fonts/opensans-light.woff) format('woff')}@font-face{font-family:'Open Sans';font-style:normal;font-weight:400;src:local('Open Sans'),local('OpenSans'),url(fonts/opensans-regular.woff) format('woff')}@font-face{font-family:'Open Sans';font-style:normal;font-weight:600;src:local('Open Sans Semibold'),local('OpenSans-Semibold'),url(fonts/opensans-semibold.woff) format('woff')}@font-face{font-family:'Open Sans';font-style:normal;font-weight:700;src:local('Open Sans Semibold'),local('OpenSans-Semibold'),url(fonts/opensans-semibold.woff) format('woff')}.util.accessible-text,.util.accessible-text a,.util.accessible-text a:active,.util.accessible-text a:focus,.util.accessible-text a:hover,.util.accessible-text a:link,.util.accessible-text a:visited{position:absolute!important;clip:rect(1px 1px 1px 1px);clip:rect(1px,1px,1px,1px);padding:0!important;border:0!important;height:1px!important;width:1px!important;overflow:hidden}.util.small{font-size:.5em!important}.util.medium{font-size:1em!important}.util.large{font-size:1.5em!important}.util.xlarge{font-size:2em!important}.util.uppercase{text-transform:uppercase}.util.lowercase{text-transform:lowercase}.util.capitalize{text-transform:capitalize}.jpui.documentviewer .document button,.jpui.documentviewer .document select,.jpui.icon{text-transform:none}.util.aligned.left{text-align:left}.util.aligned.center{text-align:center}.util.aligned.right{text-align:right}.util.aligned.justify{text-align:justify}.util.hidden{display:none!important;visibility:hidden!important}.util.focus :focus{outline:0}.util.focus :focus.focus:focus{outline:#717171 dashed 1px}.util.focus :focus.focus:focus.onDark:focus{outline:#959595 dashed 1px}.util.focus :focus.focus:focus.onLight:focus,.util.focus a:focus{outline:#717171 dashed 1px}.util.clearfix:after,.util.clearfix:before,.util.container-fluid:after,.util.container-fluid:before,.util.container:after,.util.container:before,.util.row:after,.util.row:before{content:"";display:table}.util.clearfix:after,.util.container-fluid:after,.util.container:after,.util.row:after{clear:both}@media print{*{border-color:#000!important;font-size:.7rem;color:#000}.util.print-hide{display:none!important}.util.print-hide-visibility{visibility:hidden}.util.print-show-block{display:block!important}.util.print-show-inline{display:inline!important}.util.print-show-inline-block{display:inline-block!important}.util.print-width-100-percent{width:100%!important}.util.print-color{color:#000!important}.util.print-border-none{border:none!important}.util.print-text-align-left{text-align:left!important}.util.print-background-none{background:0 0!important}.util.print-position-initial{position:initial;top:0!important;-webkit-transform:translateY(0);-ms-transform:translateY(0);transform:translateY(0)}.util.print-height-auto{height:auto!important}.util.print-nomargin{margin:0!important}}.jpui.accordion .header .iconBox i,.jpui.alert.primary.inverted.dark .toggleDiv.open i,.jpui.alert.primary.inverted.error .toggleDiv.open i,.jpui.alert.primary.inverted.info .toggleDiv.open i,.jpui.alert.primary.inverted.success .toggleDiv.open i,.jpui.alert.primary.inverted.warning .toggleDiv.open i{-webkit-transform:rotate(0);-moz-transform:rotate(0);-ms-transform:rotate(0);-o-transform:rotate(0)}@media print{*{font-size:.7rem}}@media print and (min-width:0){.col-lg-1,.col-lg-10,.col-lg-11,.col-lg-12,.col-lg-2,.col-lg-3,.col-lg-4,.col-lg-5,.col-lg-6,.col-lg-7,.col-lg-8,.col-lg-9,.col-md-1,.col-md-10,.col-md-11,.col-md-12,.col-md-2,.col-md-3,.col-md-4,.col-md-5,.col-md-6,.col-md-7,.col-md-8,.col-md-9,.col-sm-1,.col-sm-10,.col-sm-11,.col-sm-12,.col-sm-2,.col-sm-3,.col-sm-4,.col-sm-5,.col-sm-6,.col-sm-7,.col-sm-8,.col-sm-9{float:left!important}.col-sm-12{width:100%!important}.col-sm-11{width:91.66666667%!important}.col-sm-10{width:83.33333333%!important}.col-sm-9{width:75%!important}.col-sm-8{width:66.66666667%!important}.col-sm-7{width:58.33333333%!important}.col-sm-6{width:50%!important}.col-sm-5{width:41.66666667%!important}.col-sm-4{width:33.33333333%!important}.col-sm-3{width:25%!important}.col-sm-2{width:16.66666667%!important}.col-sm-1{width:8.33333333%!important}.col-sm-pull-12{right:100%!important}.col-sm-pull-11{right:91.66666667%!important}.col-sm-pull-10{right:83.33333333%!important}.col-sm-pull-9{right:75%!important}.col-sm-pull-8{right:66.66666667%!important}.col-sm-pull-7{right:58.33333333%!important}.col-sm-pull-6{right:50%!important}.col-sm-pull-5{right:41.66666667%!important}.col-sm-pull-4{right:33.33333333%!important}.col-sm-pull-3{right:25%!important}.col-sm-pull-2{right:16.66666667%!important}.col-sm-pull-1{right:8.33333333%!important}.col-sm-pull-0{right:auto!important}.col-sm-push-12{left:100%!important}.col-sm-push-11{left:91.66666667%!important}.col-sm-push-10{left:83.33333333%!important}.col-sm-push-9{left:75%!important}.col-sm-push-8{left:66.66666667%!important}.col-sm-push-7{left:58.33333333%!important}.col-sm-push-6{left:50%!important}.col-sm-push-5{left:41.66666667%!important}.col-sm-push-4{left:33.33333333%!important}.col-sm-push-3{left:25%!important}.col-sm-push-2{left:16.66666667%!important}.col-sm-push-1{left:8.33333333%!important}.col-sm-push-0{left:auto!important}.col-sm-offset-12{margin-left:100%!important}.col-sm-offset-11{margin-left:91.66666667%!important}.col-sm-offset-10{margin-left:83.33333333%!important}.col-sm-offset-9{margin-left:75%!important}.col-sm-offset-8{margin-left:66.66666667%!important}.col-sm-offset-7{margin-left:58.33333333%!important}.col-sm-offset-6{margin-left:50%!important}.col-sm-offset-5{margin-left:41.66666667%!important}.col-sm-offset-4{margin-left:33.33333333%!important}.col-sm-offset-3{margin-left:25%!important}.col-sm-offset-2{margin-left:16.66666667%!important}.col-sm-offset-1{margin-left:8.33333333%!important}.col-sm-offset-0{margin-left:0!important}.col-md-12{width:100%!important}.col-md-11{width:91.66666667%!important}.col-md-10{width:83.33333333%!important}.col-md-9{width:75%!important}.col-md-8{width:66.66666667%!important}.col-md-7{width:58.33333333%!important}.col-md-6{width:50%!important}.col-md-5{width:41.66666667%!important}.col-md-4{width:33.33333333%!important}.col-md-3{width:25%!important}.col-md-2{width:16.66666667%!important}.col-md-1{width:8.33333333%!important}.col-md-pull-12{right:100%!important}.col-md-pull-11{right:91.66666667%!important}.col-md-pull-10{right:83.33333333%!important}.col-md-pull-9{right:75%!important}.col-md-pull-8{right:66.66666667%!important}.col-md-pull-7{right:58.33333333%!important}.col-md-pull-6{right:50%!important}.col-md-pull-5{right:41.66666667%!important}.col-md-pull-4{right:33.33333333%!important}.col-md-pull-3{right:25%!important}.col-md-pull-2{right:16.66666667%!important}.col-md-pull-1{right:8.33333333%!important}.col-md-pull-0{right:auto!important}.col-md-push-12{left:100%!important}.col-md-push-11{left:91.66666667%!important}.col-md-push-10{left:83.33333333%!important}.col-md-push-9{left:75%!important}.col-md-push-8{left:66.66666667%!important}.col-md-push-7{left:58.33333333%!important}.col-md-push-6{left:50%!important}.col-md-push-5{left:41.66666667%!important}.col-md-push-4{left:33.33333333%!important}.col-md-push-3{left:25%!important}.col-md-push-2{left:16.66666667%!important}.col-md-push-1{left:8.33333333%!important}.col-md-push-0{left:auto!important}.col-md-offset-12{margin-left:100%!important}.col-md-offset-11{margin-left:91.66666667%!important}.col-md-offset-10{margin-left:83.33333333%!important}.col-md-offset-9{margin-left:75%!important}.col-md-offset-8{margin-left:66.66666667%!important}.col-md-offset-7{margin-left:58.33333333%!important}.col-md-offset-6{margin-left:50%!important}.col-md-offset-5{margin-left:41.66666667%!important}.col-md-offset-4{margin-left:33.33333333%!important}.col-md-offset-3{margin-left:25%!important}.col-md-offset-2{margin-left:16.66666667%!important}.col-md-offset-1{margin-left:8.33333333%!important}.col-md-offset-0{margin-left:0!important}.col-lg-12{width:100%!important}.col-lg-11{width:91.66666667%!important}.col-lg-10{width:83.33333333%!important}.col-lg-9{width:75%!important}.col-lg-8{width:66.66666667%!important}.col-lg-7{width:58.33333333%!important}.col-lg-6{width:50%!important}.col-lg-5{width:41.66666667%!important}.col-lg-4{width:33.33333333%!important}.col-lg-3{width:25%!important}.col-lg-2{width:16.66666667%!important}.col-lg-1{width:8.33333333%!important}.col-lg-pull-12{right:100%!important}.col-lg-pull-11{right:91.66666667%!important}.col-lg-pull-10{right:83.33333333%!important}.col-lg-pull-9{right:75%!important}.col-lg-pull-8{right:66.66666667%!important}.col-lg-pull-7{right:58.33333333%!important}.col-lg-pull-6{right:50%!important}.col-lg-pull-5{right:41.66666667%!important}.col-lg-pull-4{right:33.33333333%!important}.col-lg-pull-3{right:25%!important}.col-lg-pull-2{right:16.66666667%!important}.col-lg-pull-1{right:8.33333333%!important}.col-lg-pull-0{right:auto!important}.col-lg-push-12{left:100%!important}.col-lg-push-11{left:91.66666667%!important}.col-lg-push-10{left:83.33333333%!important}.col-lg-push-9{left:75%!important}.col-lg-push-8{left:66.66666667%!important}.col-lg-push-7{left:58.33333333%!important}.col-lg-push-6{left:50%!important}.col-lg-push-5{left:41.66666667%!important}.col-lg-push-4{left:33.33333333%!important}.col-lg-push-3{left:25%!important}.col-lg-push-2{left:16.66666667%!important}.col-lg-push-1{left:8.33333333%!important}.col-lg-push-0{left:auto!important}.col-lg-offset-12{margin-left:100%!important}.col-lg-offset-11{margin-left:91.66666667%!important}.col-lg-offset-10{margin-left:83.33333333%!important}.col-lg-offset-9{margin-left:75%!important}.col-lg-offset-8{margin-left:66.66666667%!important}.col-lg-offset-7{margin-left:58.33333333%!important}.col-lg-offset-6{margin-left:50%!important}.col-lg-offset-5{margin-left:41.66666667%!important}.col-lg-offset-4{margin-left:33.33333333%!important}.col-lg-offset-3{margin-left:25%!important}.col-lg-offset-2{margin-left:16.66666667%!important}.col-lg-offset-1{margin-left:8.33333333%!important}.col-lg-offset-0{margin-left:0!important}}.util.blurred{filter:progid:DXImageTransform.Microsoft.Blur(PixelRadius='5')}:focus{outline:0}:focus.focus:focus{outline:#717171 dashed 1px}:focus.focus:focus.onDark:focus{outline:#959595 dashed 1px}.jpui.checkbox input[type=checkbox]:focus+label div,:focus.focus:focus.onLight:focus,a:focus{outline:#717171 dashed 1px}.jpui.background.primary{background-color:#fff}.jpui.background.secondary{background-color:#f3f0e9}.jpui.accordion{border:1px solid #CCC;margin-bottom:.5em}.jpui.accordion:last-child{margin-bottom:0}.jpui.accordion a{display:block;text-decoration:none;color:#414042;height:auto;width:auto}.jpui.accordion .header{display:table}.jpui.accordion .header .display{display:table-cell;vertical-align:middle;padding-top:1em;padding-bottom:1em;padding-right:.5em;height:auto;color:#414042}.jpui.accordion .header .display span{text-decoration:none;font-size:1em;margin:0;display:inline}.jpui.accordion .header.sub .display{padding-bottom:0}.jpui.accordion .header.sub .iconBox{padding-top:1em}.jpui.accordion .header .iconBox{display:table-cell;vertical-align:middle;padding-left:1em;padding-right:.5em}.jpui.accordion .header .iconBox i{color:#0b6efd}.jpui.accordion .blockContainer{display:none;visibility:hidden;border-top:1px solid #CCC}.jpui.accordion.responsive,.jpui.accordion.responsive .blockContainer{border:none}.jpui.accordion dd .subtitle{padding-top:.5em;padding-bottom:.5em;padding-left:3.25em;font-size:.85em}.jpui.accordion.open .header.sub{padding-bottom:1em}.jpui.accordion.open .header.sub.persist,.jpui.accordion.responsive .header.sub{padding-bottom:0}.jpui.accordion.open .subtitle{display:none;visibility:hidden}.jpui.accordion.open .subtitle.persist{display:block;visibility:visible}.jpui.accordion.open .blockContainer{display:block;visibility:visible;background-color:#EDEDED}.jpui.accordion.responsive .subtitle{display:block}.jpui.accordion.responsive.open{background-color:#EDEDED}.jpui.accordion.responsive.open .subtitle{display:none;visibility:hidden}@media (min-width:992px){.jpui.accordion.responsive{border:1px solid #CCC}.jpui.accordion.responsive.open{background-color:#fff}.jpui.accordion.responsive.open .header.sub{padding-bottom:1em}.jpui.accordion.responsive.open .subtitle{visibility:hidden}.jpui.accordion.responsive .blockContainer{border-top:1px solid #CCC}}.jpui.account.details{width:100%;overflow:hidden}.jpui.account.details.active{border-top:8px solid #00578C}.jpui.alert{position:relative;padding:1em;border:.063em solid transparent;margin:.5em 0;opacity:.9;border-radius:.2em}.jpui.alert.info{color:#FFF!important;background-color:#126bc5}.jpui.alert.info.inverted{border:1px solid #126bc5!important;color:#126bc5!important;background-color:#FFF}.jpui.alert.success{color:#FFF!important;background-color:#128842}.jpui.alert.success.inverted{border:1px solid #128842!important;color:#128842!important;background-color:#FFF}.jpui.alert.warning{color:#FFF!important;background-color:#af4317}.jpui.alert.warning.inverted{border:1px solid #af4317!important;color:#af4317!important;background-color:#FFF}.jpui.alert.error{color:#FFF!important;background-color:#bf2155}.jpui.alert.error.inverted{border:1px solid #bf2155!important;color:#bf2155!important;background-color:#FFF}.jpui.alert.error.inverted.dce{border:none!important;padding:1em 0!important}.jpui.alert.error.inverted .message{color:#717171}.jpui.alert.primary.inverted{padding:0;background-color:transparent}.jpui.alert.primary.inverted.dark,.jpui.alert.primary.inverted.error,.jpui.alert.primary.inverted.info,.jpui.alert.primary.inverted.success,.jpui.alert.primary.inverted.warning{border:none!important}.jpui.alert.primary.inverted.dark .title,.jpui.alert.primary.inverted.error .title,.jpui.alert.primary.inverted.info .title,.jpui.alert.primary.inverted.success .title,.jpui.alert.primary.inverted.warning .title{font-weight:400;font-size:1.125em;margin:1px 1px .25em}@media (min-width:767px){.jpui.alert.primary.inverted.dark .title,.jpui.alert.primary.inverted.error .title,.jpui.alert.primary.inverted.info .title,.jpui.alert.primary.inverted.success .title,.jpui.alert.primary.inverted.warning .title{font-size:1.25em;font-weight:300;line-height:28px;margin:1px 1px .45em}}.jpui.alert.primary.inverted.dark .toggleDiv,.jpui.alert.primary.inverted.error .toggleDiv,.jpui.alert.primary.inverted.info .toggleDiv,.jpui.alert.primary.inverted.success .toggleDiv,.jpui.alert.primary.inverted.warning .toggleDiv{padding-top:.5em;padding-bottom:.5em}.jpui.alert.primary.inverted.dark .toggleDiv .toggleMessage,.jpui.alert.primary.inverted.error .toggleDiv .toggleMessage,.jpui.alert.primary.inverted.info .toggleDiv .toggleMessage,.jpui.alert.primary.inverted.success .toggleDiv .toggleMessage,.jpui.alert.primary.inverted.warning .toggleDiv .toggleMessage{color:#0b6efd;overflow:visible;margin:1px}.jpui.alert.primary.inverted.dark .toggleDiv i,.jpui.alert.primary.inverted.error .toggleDiv i,.jpui.alert.primary.inverted.info .toggleDiv i,.jpui.alert.primary.inverted.success .toggleDiv i,.jpui.alert.primary.inverted.warning .toggleDiv i{color:#414042}.jpui.alert.primary.inverted.dark .message,.jpui.alert.primary.inverted.error .message,.jpui.alert.primary.inverted.info .message,.jpui.alert.primary.inverted.success .message,.jpui.alert.primary.inverted.warning .message{display:none;font-weight:400;font-size:.875em}@media (min-width:768px){.jpui.alert.primary.inverted.dark .toggleDiv,.jpui.alert.primary.inverted.error .toggleDiv,.jpui.alert.primary.inverted.info .toggleDiv,.jpui.alert.primary.inverted.success .toggleDiv,.jpui.alert.primary.inverted.warning .toggleDiv{display:none}.jpui.alert.primary.inverted.dark .message,.jpui.alert.primary.inverted.error .message,.jpui.alert.primary.inverted.info .message,.jpui.alert.primary.inverted.success .message,.jpui.alert.primary.inverted.warning .message{display:block;height:auto!important;opacity:1!important;line-height:20px}}.jpui.alert.primary.inverted.dark .message.open,.jpui.alert.primary.inverted.error .message.open,.jpui.alert.primary.inverted.info .message.open,.jpui.alert.primary.inverted.success .message.open,.jpui.alert.primary.inverted.warning .message.open{border-top:2px dashed #717171;color:#717171;padding-top:.5em;display:block;height:auto}@media (min-width:768px){.jpui.alert.primary.inverted.dark .message.open,.jpui.alert.primary.inverted.error .message.open,.jpui.alert.primary.inverted.info .message.open,.jpui.alert.primary.inverted.success .message.open,.jpui.alert.primary.inverted.warning .message.open{border-top:none;padding-top:0}}.jpui.alert.primary.inverted.dark .message ul,.jpui.alert.primary.inverted.error .message ul,.jpui.alert.primary.inverted.info .message ul,.jpui.alert.primary.inverted.success .message ul,.jpui.alert.primary.inverted.warning .message ul{margin-top:1.429em;margin-bottom:1.429em;padding-left:2.57em}.jpui.alert.primary.inverted.dark.dark .title,.jpui.alert.primary.inverted.dark.success .title,.jpui.alert.primary.inverted.error.dark .title,.jpui.alert.primary.inverted.error.success .title,.jpui.alert.primary.inverted.info.dark .title,.jpui.alert.primary.inverted.info.success .title,.jpui.alert.primary.inverted.success.dark .title,.jpui.alert.primary.inverted.success.success .title,.jpui.alert.primary.inverted.warning.dark .title,.jpui.alert.primary.inverted.warning.success .title{color:#414042!important}.jpui.alert.primary.inverted.dark.dark .message,.jpui.alert.primary.inverted.dark.success .message,.jpui.alert.primary.inverted.error.dark .message,.jpui.alert.primary.inverted.error.success .message,.jpui.alert.primary.inverted.info.dark .message,.jpui.alert.primary.inverted.info.success .message,.jpui.alert.primary.inverted.success.dark .message,.jpui.alert.primary.inverted.success.success .message,.jpui.alert.primary.inverted.warning.dark .message,.jpui.alert.primary.inverted.warning.success .message{color:#717171!important}.jpui.alert.primary.inverted.dark.error .title,.jpui.alert.primary.inverted.error.error .title,.jpui.alert.primary.inverted.info.error .title,.jpui.alert.primary.inverted.success.error .title,.jpui.alert.primary.inverted.warning.error .title{color:#bf2155}.jpui.alert.primary.inverted.error .message.open{color:#717171}.jpui.alert.primary a{color:#126bc5}.jpui.alert.primary>.icon{font-size:20px;margin-right:.75em;margin-top:.3125em;float:left}@media (max-width:768px){.jpui.alert.primary.inverted.dark .message ul,.jpui.alert.primary.inverted.error .message ul,.jpui.alert.primary.inverted.info .message ul,.jpui.alert.primary.inverted.success .message ul,.jpui.alert.primary.inverted.warning .message ul{padding-left:1.5em}.jpui.alert.primary>.icon{margin-top:.25em}.jpui.alert.primary>.icon i{font-size:.875em;height:1.429em;width:1.429em}}.jpui.alert.primary .icon.background{position:absolute;background-color:#FFF;border-radius:50%;width:16px;height:15px;top:5px;left:1px;z-index:-1}.jpui.alert.primary .content.wrap{padding-top:.25em;overflow:hidden}.jpui.alert .header{display:inline-block;margin:1em 0 0}.jpui.alert .message{font-size:.938em;margin-right:2em;display:block}.jpui.alert .button{margin:1em 1em 0 0}.jpui.alert .actions{margin-top:1em}.jpui.alert .actions:after,.jpui.alert .actions:before{content:"";display:table}.jpui.alert .actions:after{clear:both}.jpui.alert .actions .button{margin-right:1em}.jpui.alert .icon.close{position:absolute;top:1em;right:1em;line-height:1;cursor:pointer;background:0;border:0}.jpui.alert .icon.close:hover{opacity:.6}.jpui.badge{display:inline-block;min-width:18px;min-height:12px;padding:3px;border:1px solid #bf2155;border-radius:10px;box-shadow:1px 1px 2px #7f7f7f;background-color:#bf2155;color:#fff;font-style:normal;font-size:12px;text-align:center;white-space:nowrap;vertical-align:baseline;line-height:11px}.jpui.badge.flat{border-color:#000;background-color:#fff;box-shadow:none;color:#000}.jpui.button{font-size:16px;font-weight:400;color:#666;background-color:#ededed;border:none;margin:.5em;border-radius:.3125em;box-sizing:border-box;text-align:center;white-space:nowrap;transition:background-color .4s ease;-webkit-padding-before:0;-webkit-padding-end:0;-webkit-padding-after:0;-webkit-padding-start:0}.jpui.button .label{display:inline-block;line-height:40px;margin:0 1.5em}.jpui.button:hover{background-color:#dfe4e8}.jpui.button:active{background-color:#f9f6f3}.jpui.button:disabled{background-color:#8e8e8e;border:none;cursor:default}.jpui.button.onbackground{background-color:#e5e5e5}.jpui.button.primary{background-color:#0b6efd;border:none}.jpui.button.primary:hover{background-color:#007ac0}.jpui.button.primary:active{background-color:#004c96}.jpui.button.primary:disabled{background-color:#8e8e8e;border:none;color:#ccc;cursor:default}.jpui.button.fluid{margin-left:0;margin-right:0;width:100%}.jpui.button.fluid .label{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.jpui.button.small .label{line-height:32px}.jpui.carousel{overflow:hidden}.jpui.carousel .left-gallery,.jpui.carousel .main-gallery,.jpui.carousel .right-gallery{position:relative;display:inline-block}.jpui.carousel .gallery{margin:0 -100%;position:relative;text-align:center}.jpui.carousel .main-gallery{width:236px;margin:0 10px}.jpui.carousel .main-gallery:after{border:solid;border-color:#FFF transparent;border-width:0 29px 22px;bottom:-1px;content:"";left:50%;margin-left:-22px;position:absolute;z-index:2}.jpui.carousel .item{display:none;margin:0;overflow:hidden;text-align:center}.jpui.carousel .main-gallery-img-link{text-decoration:none}.jpui.carousel .image-container{position:absolute;top:0;left:0;width:100%;height:100%}.jpui.carousel .image-container .main-gallery-img{display:block;height:auto;margin:0 auto;max-width:100%}.jpui.carousel .image-container .left-gallery-img,.jpui.carousel .image-container .right-gallery-img{background-repeat:no-repeat;background-size:auto 100%;height:100%;width:100%}.jpui.carousel .image-container .right-gallery-img{background-position:left top}.jpui.carousel .image-container .left-gallery-img{background-position:right top}.jpui.carousel .item,.jpui.carousel .left-gallery-overlay,.jpui.carousel .main-gallery-overlay,.jpui.carousel .right-gallery-overlay{height:132px;left:0;opacity:0;position:absolute;top:0;width:100%}.jpui.carousel .left-gallery-overlay,.jpui.carousel .main-gallery-overlay,.jpui.carousel .right-gallery-overlay{opacity:1;pointer-events:none;z-index:1}.jpui.carousel .main-gallery-overlay{background:-webkit-linear-gradient(transparent 50%,#3d3734 100%);background:linear-gradient(transparent 50%,#3d3734 100%)}.jpui.carousel .left-gallery-overlay{background:-webkit-linear-gradient(left,#fff,transparent);background:linear-gradient(to right,#fff,transparent)}.jpui.carousel .right-gallery-overlay{background:-webkit-linear-gradient(left,transparent,#fff);background:linear-gradient(to right,transparent,#fff)}.jpui.carousel .left-gallery,.jpui.carousel .right-gallery{width:32px}.jpui.carousel .controls{position:relative;text-align:center}.jpui.carousel .controls-dot{background:0 0;border:1px solid #ccc;border-radius:50%;height:12px;width:12px}.jpui.carousel .control-button{display:inline-block;text-align:center;text-decoration:none;margin:0 .25em}.jpui.carousel .control-button .controls-ada-slide-focus{display:none}.jpui.carousel .control-button .controls-ada-slide{display:block}.jpui.carousel .control-button:first-of-type{margin-left:0}.jpui.carousel .control-button:last-of-type{margin-right:0}.jpui.carousel .carousel-content,.jpui.carousel .carousel-content .carousel-content-link-container{width:236px;margin:0 auto;position:relative}.jpui.carousel .carousel-content{text-align:center;z-index:1}.jpui.carousel .carousel-content .carousel-content-text-xs{color:#3d3734;left:50%;margin:0 0 0 -118px;opacity:0;pointer-events:none;position:absolute;width:236px}.jpui.carousel .carousel-content .carousel-content-link{color:#126bc5;display:none;opacity:0;position:absolute;text-decoration:none}.jpui.carousel .item.sideFocus,.jpui.carousel .item.slideFocus{position:relative;display:block;opacity:1}.jpui.carousel .carousel-content .carousel-content-link .carousel-content-link-icon{font-size:.7em}.jpui.carousel .nav-icon-link{color:#666;font-size:2em;position:absolute;top:.5em}.jpui.carousel .nav-icon-link.left{left:0}.jpui.carousel .nav-icon-link.right{right:0}.jpui.carousel .item.slideFocus{pointer-events:auto}.jpui.select .wrap span,.jpui.styledselect .selectClassic .wrap span{pointer-events:none}.jpui.carousel .control-button.dotFocus .controls-dot{background:#126bc5;border:1px solid #126bc5}.jpui.carousel .control-button.dotFocus .controls-ada-slide-focus{display:block}.jpui.carousel .control-button.dotFocus .controls-ada-slide{display:none}.jpui.carousel .carousel-content-link.mainLinkFocus,.jpui.carousel .carousel-content-text-xs.contentXsFocus{display:block;opacity:1;position:relative}@media (min-width:768px){.jpui.carousel .item,.jpui.carousel .left-gallery-overlay,.jpui.carousel .main-gallery-overlay,.jpui.carousel .right-gallery-overlay{height:286px}.jpui.carousel .main-gallery{width:508px}.jpui.carousel .carousel-content{width:718px}.jpui.carousel .carousel-content .carousel-content-link-container{padding:1em 0;width:508px}.jpui.carousel .left-gallery,.jpui.carousel .right-gallery{width:105px}.jpui.carousel .carousel-content-text{bottom:0;color:#eee;padding:0 10%;pointer-events:none;position:absolute;width:100%;z-index:1}.jpui.carousel .carousel-content-text p{font-size:20px}.jpui.carousel .carousel-content .carousel-content-text-xs{display:none}}@media (min-width:992px){.jpui.carousel .item,.jpui.carousel .left-gallery-overlay,.jpui.carousel .main-gallery-overlay,.jpui.carousel .right-gallery-overlay{height:338px}.jpui.carousel .main-gallery{width:600px}.jpui.carousel .carousel-content{width:832px}.jpui.carousel .carousel-content .carousel-content-link-container{width:600px}.jpui.carousel .left-gallery,.jpui.carousel .right-gallery{width:116px}}.jpui.checkbox input[type=checkbox]{position:absolute!important;clip:rect(1px 1px 1px 1px);clip:rect(1px,1px,1px,1px);padding:0!important;border:0!important;height:1px!important;width:1px!important;overflow:hidden}.jpui.checkbox input[type=checkbox]+label{cursor:pointer}.jpui.checkbox input[type=checkbox]+label div{width:20px;height:20px;padding:1px;line-height:12px;border:1px solid #959595;border-radius:3px;display:inline-block;position:relative;top:2px;background-color:#fff}.jpui.checkbox input[type=checkbox]+label div .icon{font-size:17px;bottom:0;left:1px;display:none;color:#fff;position:absolute}.jpui.checkbox input[type=checkbox]:checked+label div{background:#0b6efd;border:1px solid #0b6efd}.jpui.checkbox input[type=checkbox]:checked+label div .icon{display:inline}.jpui.checkbox input[type=checkbox]:disabled+label div{border:1px solid #959595;background:#fff}.jpui.checkbox input[type=checkbox]:disabled+label div .icon{display:inline;color:#959595}.jpui.checkbox input[type=checkbox]:disabled:not(:checked)+label div .icon{display:none}.jpui.checkbox.error input[type=checkbox]+label div{border:2px solid #bf2155;background:#fff}.jpui.checkbox.error input[type=checkbox]+label .checkbox-label{font-weight:600;color:#bf2155}.jpui.checkbox.error input[type=checkbox]:checked+label div{background:#bf2155;border:2px solid #bf2155}.jpui.checkbox.error input[type=checkbox]:checked+label div .icon{display:inline;left:0}.jpui.checkbox .checkbox-label{margin-left:5px;position:relative;bottom:2px}.jpui.datepicker{position:relative}.jpui.datepicker .text{margin-top:0}.jpui.datepicker .wrap{padding:0;position:relative;display:inline-table;vertical-align:middle;width:100%}.jpui.datepicker .wrap .input-icon{position:absolute;top:0;width:auto;font-size:1em;padding:.5em .75em}.jpui.datepicker .wrap .input{display:inline-block}.jpui.datepicker .wrap.left .input-icon{left:0;padding:.91em .75em}.jpui.datepicker .wrap.left .input{padding-left:1.75em}.jpui.datepicker .wrap.right .input-icon{right:0;width:auto;padding:.91em .75em}.jpui.datepicker .wrap.right .input{padding-right:2.275em}.jpui.datepicker .disabled{opacity:.35}.jpui.datepicker a{color:#ccc}.jpui.datepicker #right-icon:focus{outline:0}.jpui.datepicker #right-icon:focus .icon,.jpui.datepicker .next:focus,.jpui.datepicker .prev:focus{outline:#717171 dashed 1px}.jpui.datepicker .input{margin-bottom:0}.jpui.datepicker .icon{font-weight:400;color:#757575}.jpui.datepicker .icon span{width:1px;padding:0}.jpui.datepicker .calendars-container{display:none;z-index:99999;position:absolute}.jpui.datepicker .calendars{position:absolute;z-index:99999;line-height:1.4em;border:1px solid #ccc;background:#fff;box-shadow:5px 5px 12px 1px #ccc}.jpui.datepicker .calendar-header{font-size:24px;font-weight:300;color:#414042;padding:18px 15px 11px;line-height:.8;text-align:center}.jpui.datepicker .prev{cursor:pointer;float:left}.jpui.datepicker .next{cursor:pointer;float:right}.jpui.datepicker table.calendar{float:left;width:308px;border-collapse:separate}.jpui.datepicker table.calendar thead tr.days th{color:#717171;font-weight:400;font-size:12px;padding-bottom:2px;border-bottom:1px solid #ededed}.jpui.datepicker table.calendar tbody tr,.jpui.datepicker table.calendar tbody tr td:last-child{border:none}.jpui.datepicker table.calendar tbody tr:first-child{border-collapse:collapse!important}.jpui.grouped.table tbody,.jpui.table{border-collapse:collapse}.jpui.datepicker table.calendar tbody tr td{height:44px;width:44px;text-align:center;font-weight:400;color:#424143;font-size:18px}.jpui.datepicker table.calendar tbody tr td.calendarcell{cursor:pointer;text-align:center}.jpui.datepicker table.calendar tbody tr td.calendarcell.first:before{content:'';position:relative;left:-17px;border-left:1px solid #126BC5!important}.jpui.datepicker table.calendar tbody tr td.calendarcell.first-days,.jpui.datepicker table.calendar tbody tr td.calendarcell.last-days{font-weight:300;color:#717171;opacity:.45}.jpui.datepicker table.calendar tbody tr td.calendarcell.invalid{font-weight:300;cursor:default;color:#717171;opacity:.45}.jpui.datepicker table.calendar tbody tr td.calendarcell.invalid:hover{border:5px solid #fff;box-shadow:0 0 0 100px #fff inset;border-radius:50%}.jpui.datepicker table.calendar tbody tr td.calendarcell.today{color:#424143;border-radius:50%;border:5px solid #fff;box-shadow:inset 0 0 0 1px #126BC5}.jpui.datepicker table.calendar tbody tr td.calendarcell.selected{font-weight:600;color:#fff;border-radius:50%;border:5px solid #fff;box-shadow:0 0 0 100px #0092ff inset;opacity:1}.jpui.datepicker table.calendar tbody tr td.calendarcell.selected:focus{outline:#959595 dashed 1px}.jpui.datepicker table.calendar tbody tr td.calendarcell:hover{color:#656565;border:5px solid #fff;box-shadow:0 0 0 100px #F4F1EA inset;border-radius:50%}.jpui.datepicker table.calendar tbody tr td.calendarcell.is-pressed:focus{color:#fff;background:#0092FF;font-weight:600}.jpui.datepicker table.calendar tbody tr td.other-month{color:#757575}.jpui.datepicker.show .calendars-container{position:absolute;z-index:1002}.jpui.datepicker.show .icon{border-color:#126bc5}.jpui.datepicker.show input{border-color:#126bc5;outline:0;box-shadow:2px 2px 0 #126bc5,2px -2px 0 #126bc5,-2px 2px 0 #126bc5,-2px -2px 0 #126bc5}.jpui.description.list dt{padding-bottom:.572em}.jpui.description.list dd{display:table-cell;padding-bottom:1.25em}@media (min-width:768px){.jpui.description.list dd,.jpui.description.list dt{margin:0;padding-bottom:.875em}.jpui.description.list dt{float:left;margin-right:2em;min-width:50%;text-align:right}}.jpui.documentviewer .toolbar{text-align:right;padding:8px 0}.jpui.documentviewer .toolbar .icon,.jpui.documentviewer .toolbar a.icon{color:#717171}.jpui.documentviewer .toolbar:empty{display:none}.jpui.documentviewer .document{/*! normalize.css v3.0.2 | MIT License | git.io/normalize */background-color:#FFF;overflow-x:hidden;overflow-y:scroll;height:450px;padding:24px;border:1px solid #CCC}.jpui.documentviewer .document html{font-family:sans-serif}.jpui.documentviewer .document body{margin:0}.jpui.documentviewer .document article,.jpui.documentviewer .document aside,.jpui.documentviewer .document details,.jpui.documentviewer .document figcaption,.jpui.documentviewer .document figure,.jpui.documentviewer .document footer,.jpui.documentviewer .document header,.jpui.documentviewer .document hgroup,.jpui.documentviewer .document main,.jpui.documentviewer .document menu,.jpui.documentviewer .document nav,.jpui.documentviewer .document section,.jpui.documentviewer .document summary{display:block}.jpui.documentviewer .document audio,.jpui.documentviewer .document canvas,.jpui.documentviewer .document progress,.jpui.documentviewer .document video{display:inline-block;vertical-align:baseline}.jpui.documentviewer .document audio:not([controls]){display:none;height:0}.jpui.documentviewer .document [hidden],.jpui.documentviewer .document template{display:none}.jpui.documentviewer .document a{background-color:transparent}.jpui.documentviewer .document a:active,.jpui.documentviewer .document a:hover{outline:0}.jpui.draganddrop .item:focus,.jpui.dropdown .option:focus{outline:#717171 dashed 1px}.jpui.documentviewer .document abbr[title]{border-bottom:1px dotted}.jpui.documentviewer .document b,.jpui.documentviewer .document strong{font-weight:700}.jpui.documentviewer .document h1{font-size:2em;margin:.67em 0}.jpui.documentviewer .document mark{background:#ff0;color:#000}.jpui.documentviewer .document small{font-size:80%}.jpui.documentviewer .document sub,.jpui.documentviewer .document sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}.jpui.documentviewer .document sup{top:-.5em}.jpui.documentviewer .document sub{bottom:-.25em}.jpui.documentviewer .document img{border:0}.jpui.documentviewer .document svg:not(:root){overflow:hidden}.jpui.documentviewer .document figure{margin:1em 40px}.jpui.documentviewer .document hr{-moz-box-sizing:content-box;box-sizing:content-box;height:0}.jpui.documentviewer .document pre{overflow:auto}.jpui.documentviewer .document code,.jpui.documentviewer .document kbd,.jpui.documentviewer .document pre,.jpui.documentviewer .document samp{font-family:monospace,monospace;font-size:1em}.jpui.documentviewer .document button,.jpui.documentviewer .document input,.jpui.documentviewer .document optgroup,.jpui.documentviewer .document select,.jpui.documentviewer .document textarea{color:inherit;font:inherit;margin:0}.jpui.documentviewer .document button{overflow:visible}.jpui.documentviewer .document button,.jpui.documentviewer .document html input[type=button],.jpui.documentviewer .document input[type=reset],.jpui.documentviewer .document input[type=submit]{-webkit-appearance:button;cursor:pointer}.jpui.documentviewer .document button[disabled],.jpui.documentviewer .document html input[disabled]{cursor:default}.jpui.documentviewer .document button::-moz-focus-inner,.jpui.documentviewer .document input::-moz-focus-inner{border:0;padding:0}.jpui.documentviewer .document input{line-height:normal}.jpui.documentviewer .document input[type=checkbox],.jpui.documentviewer .document input[type=radio]{-moz-box-sizing:border-box;box-sizing:border-box;padding:0}.jpui.documentviewer .document input[type=number]::-webkit-inner-spin-button,.jpui.documentviewer .document input[type=number]::-webkit-outer-spin-button{height:auto}.jpui.documentviewer .document input[type=search]{-webkit-appearance:textfield;-moz-box-sizing:content-box;box-sizing:content-box}.jpui.documentviewer .document input[type=search]::-webkit-search-cancel-button,.jpui.documentviewer .document input[type=search]::-webkit-search-decoration{-webkit-appearance:none}.jpui.documentviewer .document fieldset{border:1px solid silver;margin:0 2px;padding:.35em .625em .75em}.jpui.documentviewer .document legend{border:0;padding:0}.jpui.documentviewer .document textarea{overflow:auto}.jpui.documentviewer .document optgroup{font-weight:700}.jpui.documentviewer .document table{border-collapse:collapse;border-spacing:0}.jpui.documentviewer .document td,.jpui.documentviewer .document th{padding:0}@media print{.jpui.documentviewer .document,.jpui.documentviewer .document *{visibility:visible}.jpui.documentviewer .document{position:absolute;overflow:visible!important;height:auto!important;border:none!important;left:0;top:0}}.jpui.draganddrop{list-style-type:decimal}.jpui.draganddrop .item{position:relative;height:40px;line-height:40px;width:100%;border:1px solid #ccc;margin:5px}.jpui.draganddrop .item.droptarget{background-color:#0092ff;opacity:1!important}.jpui.draganddrop .item.droptarget>.text{color:#fff;font-weight:600}.jpui.draganddrop .item.droptarget>.after,.jpui.draganddrop .item.droptarget>.before{color:#fff}.jpui.draganddrop .text{position:absolute;left:34px;width:85%;overflow:hidden;white-space:nowrap}.jpui.draganddrop .after,.jpui.draganddrop .before{position:absolute;top:3px;color:#999;font-size:32px}.jpui.draganddrop .before{left:-3px}.jpui.draganddrop .after{right:-3px}.jpui.dropdown{font-size:1em;-webkit-user-select:none;-moz-user-select:-moz-none;user-select:none;clear:both}.jpui.dropdown,.jpui.dropdown .option{-khtml-user-select:none;-moz-user-select:none;-ms-user-select:none}.jpui.dropdown .iconwrap .icon{margin-top:4px;cursor:pointer}.jpui.dropdown .icon{float:right}.jpui.dropdown .list-container{position:relative;margin-top:5px}.jpui.dropdown .list{display:none;list-style:none;border:1px solid rgba(0,0,0,.17);box-shadow:3px 3px 6px #ccc;padding:0;margin:0;background:#fff;z-index:999;text-align:left;position:absolute;width:100%}.jpui.dropdown .option{cursor:pointer;overflow:auto;width:100%}.jpui.dropdown .option.disabled{color:#ccc}.jpui.dropdown .option:focus,.jpui.dropdown .option:hover{background:#f3f0e9;color:#656565}.jpui.dropdown .option.is-pressed:focus{color:#fff;background:#0092ff}.jpui.dropdown .option.active{padding-left:0;border-left:.5em solid #0092ff}.jpui.dropdown.show .list{display:block}.jpui.dropdown ul{list-style-type:none;padding:0}.jpui.dropdown .button{border:1px solid #999;box-shadow:3px 3px 6px #ccc}.jpui.dropdown .input{font-weight:400;line-height:1.5em;cursor:pointer;overflow-x:hidden;text-overflow:ellipsis;display:inline-block}.jpui.dropdown .input:empty:before{content:attr(placeholder);color:#a9a9a9}.jpui.dropdown .input:focus{outline:#717171 dashed 1px;box-shadow:none}.jpui.dropdown .wrap{position:relative;display:inline-table;vertical-align:middle;width:100%}.jpui.dropdown .wrap .input-icon{position:absolute;top:0;width:auto;font-size:1em;padding:.5em .75em}.jpui.dropdown .wrap .input{display:inline-block}.jpui.dropdown .wrap.left .input-icon{left:0;padding:.91em .75em}.jpui.dropdown .wrap.left .input{padding-left:1.75em}.jpui.dropdown .wrap.right .input-icon{right:0;width:auto;padding:.91em .75em}.jpui.dropdown .wrap.right .input{padding-right:2.275em}.jpui.dropdown .input{height:auto;margin-bottom:0;color:#414042;background-color:#ededed;border:none}.jpui.dropdown.show .list{margin:4px 0}.jpui.dropdown .option{padding:0;-webkit-user-select:none;-moz-user-select:-moz-none;user-select:none}.jpui.dropdown .option a{-moz-text-decoration-color:inherit;text-decoration-color:inherit;display:block;padding-left:1.5em}.jpui.dropdown .option a:hover{background-color:#F3F0E9;color:#414042}.jpui.dropdown .option a:link{color:inherit}.jpui.dropdown .option span{display:block;padding:1em 1em 1em 1.5em;height:100%;width:100%}.jpui.dropdown .option span:hover{background-color:#F3F0E9;color:#414042}.jpui.dropdown .option.disabled span:hover{color:#ccc;background-color:inherit}.jpui.dropdown .option.disabled:focus{outline:0;background-color:inherit;color:#ccc}.jpui.dropdown .option.is-focused a,.jpui.dropdown .option.is-focused span{outline:-webkit-focus-ring-color auto 5px;background-color:#f3f0e9}.jpui.dropdown .option.is-focused:active span{background-color:#0092ff}.jpui.dropdown .option.active a,.jpui.dropdown .option.active span{padding-left:.5em;color:#414042;font-weight:600}.jpui.dropdown .option:hover{background-color:inherit}.jpui.dropdown .group-container .group-container{display:none}.jpui.dropdown .group-container.groupOpen .group-container,.jpui.gripperbar .gripperContent.open{display:block}.jpui.dropdown .group-container.groupOpen .group-title i{color:#717171}.jpui.dropdown .group-container.groupOpen .group-container li span{padding-left:2em}.jpui.dropdown .group-container.groupOpen .group-container li.active span{padding-left:1.5em}.jpui.dropdown .group-container .group-title{display:block;padding:1em 1em 1em 1.5em;cursor:pointer;color:#717171;font-weight:600;white-space:pre-line;-webkit-user-select:none;-khtml-user-select:none;-moz-user-select:none;-moz-user-select:-moz-none;-ms-user-select:none;user-select:none}.jpui.dropdown .group-container .group-title:focus{background-color:#f3f0e9}.jpui.dropdown .group-container .group-title a{padding:16px 16px 16px 36px}.jpui.dropdown .group-container .group-title .group-arrow{font-size:.8em;position:relative;top:6px}.jpui.dropdown.dark .input{background-color:#fff;border:2px solid #cec5bc;color:#999;border-radius:.5em;padding:.125em .75em .125em 1em}.jpui.dropdown.dark .input:hover{border:2px solid #999}.jpui.dropdown.dark .option{color:#ccc}.jpui.dropdown.dark .option:focus{background-color:#3d3734;color:#ccc;outline:#959595 dashed 1px}.jpui.dropdown.dark .option:hover{background-color:#56504d;color:#ccc}.jpui.dropdown.dark .option.is-focused span{background-color:#3d3734}.jpui.dropdown.dark .option.is-focused:active span{color:#fff;background-color:#0092ff}.jpui.dropdown.dark .option.active span{color:#ccc}.jpui.dropdown.dark .option.disabled{color:#717171}.jpui.dropdown.dark .option.disabled:focus,.jpui.dropdown.dark .option.disabled:hover{outline:0;color:#717171}.jpui.dropdown.dark .option.disabled a{color:#717171}.jpui.dropdown.dark .option.disabled a:focus,.jpui.dropdown.dark .option.disabled a:hover{color:#717171;outline:0;background-color:#3d3734}.jpui.dropdown.dark .option.disabled span{color:#717171}.jpui.dropdown.dark .option.disabled span:focus,.jpui.dropdown.dark .option.disabled span:hover{color:#717171;outline:0;background-color:#3d3734}.jpui.dropdown.dark ul,.jpui.dropdown.dark ul li span{background-color:#3d3734}.jpui.dropdown.dark ul li span:focus{background-color:#3d3734;color:#ccc}.jpui.dropdown.dark ul li span:hover{background-color:#56504d;color:#ccc}.jpui.dropdown.dark ul .group-container .group-title{color:#ccc}.jpui.dropdown.dark ul .group-container .group-title:focus{background-color:#3d3734;outline:#959595 dashed 1px}.jpui.dropdown.dark ul .group-container.groupOpen .group-title i{color:#ccc}.jpui.fieldhelpertext{margin-top:.313em;margin-left:0}.jpui.fieldhelpertext.margin-bottom{margin-bottom:10px}.jpui.gripperbar{border-bottom:1px solid #ccc;box-shadow:0 3px 3px -3px rgba(102,102,102,.27)}.jpui.gripperbar .gripperContent.closed{display:none}.jpui.gripperbar .gripperExpand{height:2.1em}.jpui.gripperbar .gripperExpand a{text-decoration:none;color:#ccc}.jpui.gripperbar .gripperExpand a i{margin-top:2px;font-size:2em}.jpui.gripperbar .gripperExpand a .closed-icon{-webkit-transform:rotate(180deg);-ms-transform:rotate(180deg);transform:rotate(180deg)}.jpui.grouped.table{font-family:'Open Sans',sans-serif;width:100%;overflow:hidden}.jpui.grouped.table th{border-top:none}.jpui.grouped.table thead>tr>th{border-bottom:none;padding:5px 10px;vertical-align:top;text-align:left;color:#403F41;font-weight:600;font-size:.875em}.jpui.grouped.table tbody>tr>td.right.text,.jpui.grouped.table thead>tr>th.right.text,.jpui.inlinemodalheader .closeWrap,.jpui.list .labelContainer{text-align:right}.jpui.grouped.table thead>tr>th:first-child{padding-left:0}.jpui.grouped.table thead>tr>th:last-child{padding-right:0}.jpui.grouped.table tbody>tr{border-bottom:1px solid #999}.jpui.grouped.table tbody>tr.no.bottom.border>td,.jpui.grouped.table tbody>tr:last-child{border-bottom:none}.jpui.grouped.table tbody>tr>td{border:none;font-size:.875em;font-weight:400;padding:5px 10px 10px;color:#403F41}.jpui.grouped.table tbody>tr:nth-child(even){background:0 0}.jpui.grouped.table tbody>tr>td.emphasize{font-size:1.125em}.jpui.grouped.table tbody>tr>td:first-child{padding-left:0}.jpui.grouped.table tbody>tr>td:last-child{padding-right:0}.jpui.grouped.table span.subtitle{color:#999;font-size:.75em;display:block;margin-top:5px}.jpui.image{position:relative;display:inline-block;vertical-align:middle;max-width:100%;background-color:transparent;line-height:0}.jpui.imageimg{display:block}.jpui.image img{width:100%}.jpui.image.xsmall img{width:100%;max-width:20px}.jpui.image.small img{width:100%;max-width:80px}.jpui.image.medium img{width:100%;max-width:150px}.jpui.image.large img{width:100%;max-width:300px}.jpui.image.xlarge img{width:100%;max-width:480px}.jpui.image.circular{overflow:hidden}.jpui.image.circular,.jpui.image.circular img{border-radius:500rem}.jpui.image.rounded,.jpui.image.rounded img{border-radius:.3125em}.jpui.image.bordered,.jpui.image.bordered img{border:1px solid rgba(0,0,0,.1)}.jpui.image.disabled,.jpui.image.disabled img{opacity:.3;cursor:default}.jpui.image.blurred img{-webkit-filter:blur(3px);filter:blur(3px)}.jpui.image.blurred.image[data-blurlevel=low] img{-webkit-filter:blur(1px);filter:blur(1px)}.jpui.image.blurred.image[data-blurlevel=medium] img{-webkit-filter:blur(3px);filter:blur(3px)}.jpui.image.blurred.image[data-blurlevel=high] img{-webkit-filter:blur(5px);filter:blur(5px)}.jpui.image.fixed{position:fixed;top:0;left:0;z-index:-1}.jpui.image.background{height:100%;width:100%;-webkit-transition:all 1s ease-out;background-size:cover;padding:0;margin:0}.jpui.image.background.blurred{overflow:hidden;-webkit-filter:blur(5px);filter:blur(5px);filter:progid:DXImageTransform.Microsoft.Blur(PixelRadius='5')}.jpui.iconwrap span{position:absolute!important;clip:rect(1px 1px 1px 1px);clip:rect(1px,1px,1px,1px);padding:0!important;border:0!important;height:1px!important;width:1px!important;overflow:hidden}.jpui.iconwrap span:focus i{outline:#717171 dashed 1px}.jpui.inlinemodalheader{position:relative;background-color:#000;box-shadow:0 4px 4px -4px rgba(0,0,0,.3)}@media print{.jpui.inlinemodalheader{width:100%!important;background-color:transparent!important;box-shadow:none}}.jpui.inlinemodalheader>div{display:table;height:100%;width:100%}.jpui.inlinemodalheader>div>*{display:table-cell;vertical-align:middle}.jpui.inlinemodalheader>div>:focus{outline:0}.jpui.inlinemodalheader .title{width:90%;margin-top:0;margin-bottom:0;padding:.462em;line-height:1.1}@media (max-width:768px){.jpui.inlinemodalheader .title{overflow:hidden;padding:.462em .5em;white-space:nowrap;text-overflow:ellipsis;line-height:1.1}}@media print{.jpui.inlinemodalheader .title{color:#000!important}}.jpui.inlinemodalheader .closeWrap:focus .icon.close{outline:#959595 dashed 1px}.jpui.inlinemodalheader.payments .closeWrap:focus .icon.close,.jpui.inlinemodalheader.profile .closeWrap:focus .icon.close{outline:#fff dashed 1px}.jpui.inlinemodalheader .icon.close{position:absolute;top:1em;right:.88em;line-height:1;cursor:pointer;text-decoration:none;background:0;border:0;font-size:1.125em;color:#FFF!important}@media (max-width:768px){.jpui.inlinemodalheader .icon.close{font-size:1em}}.jpui.inlinemodalheader .icon.close:hover{opacity:.6}.jpui.inlinemodalheader.profile{background-color:#918c86}@media print{.jpui.inlinemodalheader .icon.close{display:none!important}.jpui.inlinemodalheader.profile{background-color:transparent!important}.jpui.inlinemodalheader.profile .title{color:#000!important}}.jpui.inlinemodalheader.payments{background-color:#2ca853}@media print{.jpui.inlinemodalheader.payments{background-color:transparent!important}.jpui.inlinemodalheader.payments .title{color:#000!important}}.jpui.inlinemodalheader.classic{background-color:#d8d2c7}@media print{.jpui.inlinemodalheader.classic{background-color:transparent!important}.jpui.inlinemodalheader.classic .title{color:#000!important}}.jpui.inlinemodalheader.classic .closeWrap:focus .icon.close{outline:#717171 dashed 1px}.jpui.inlinemodalheader.classic .icon.close{color:#666!important}.jpui.inlinemodalheader.classic.blue{background-color:#0a4386}@media print{.jpui.inlinemodalheader.classic.blue{background-color:transparent!important}.jpui.inlinemodalheader.classic.blue .title{color:#000!important}}.jpui.inlinemodalheader.classic.blue .closeWrap:focus .icon.close{outline:#959595 dashed 1px}.jpui.input.error:focus,.jpui.input.textarea.error:focus{outline:0}.jpui.inlinemodalheader.classic.blue .icon.close{color:#FFF!important}.jpui.input{margin-top:.375em;padding:.5em .75em;width:100%;height:2.5em;border:1px solid #ccc;border-radius:0;-webkit-appearance:none;-webkit-user-select:text!important}.jpui.input:-ms-input-placeholder{color:#ccc}.jpui.input::-ms-clear{display:none}.jpui.input:invalid{box-shadow:none}.jpui.input:focus{border-color:#126bc5;outline:0;box-shadow:2px 2px 0 #126bc5,2px -2px 0 #126bc5,-2px 2px 0 #126bc5,-2px -2px 0 #126bc5}.jpui.input.textarea.error,.jpui.input.textarea.error:focus{border-color:#bf2155;box-shadow:2px 2px 0 #bf2155,2px -2px 0 #bf2155,-2px 2px 0 #bf2155,-2px -2px 0 #bf2155}.jpui.input.no-margin-bottom{margin-bottom:0}.jpui.input label{padding:0 0 .75em}.jpui.input.textarea:disabled{background:#fff}.jpui.input:disabled{border-color:#959595;background:#f9f6f3;box-shadow:2px 2px 0 #959595,2px -2px 0 #959595,-2px 2px 0 #959595,-2px -2px 0 #959595}.jpui.input.error,.jpui.input.error:focus{border-color:#bf2155;box-shadow:2px 2px 0 #bf2155,2px -2px 0 #bf2155,-2px 2px 0 #bf2155,-2px -2px 0 #bf2155}.jpui.input.validation-error{border:2px solid #bf2155!important}.jpui.input.validation-error:focus{border-color:none!important;outline:0!important;box-shadow:none!important;box-shadow:2px solid #bf2155!important}.jpui.navbar.vertical.category .bottom>a:focus,.jpui.navbar.vertical.subcategory .bottom>a:focus{outline:#126bc5 dashed 1px}.jpui.label{display:inline-block;vertical-align:middle;margin:-.25em .25em 0;background-color:#ededed;border:1px solid #ededed;padding:.5em .8em;color:rgba(0,0,0,.65);font-weight:400;border-radius:.325em;-moz-box-sizing:border-box;-ms-box-sizing:border-box;box-sizing:border-box;-webkit-transition:background .1s linear;transition:background .1s linear;font-size:.8125rem}.jpui.label.pointing.up:before,.jpui.label.pointing:before{top:-.4em;border-left-width:1px;border-left-style:solid;border-top-width:1px;border-top-style:solid}.jpui.label[data-arrowposition="100"]:before{left:100%}.jpui.label[data-arrowposition="99"]:before{left:99%}.jpui.label[data-arrowposition="98"]:before{left:98%}.jpui.label[data-arrowposition="97"]:before{left:97%}.jpui.label[data-arrowposition="96"]:before{left:96%}.jpui.label[data-arrowposition="95"]:before{left:95%}.jpui.label[data-arrowposition="94"]:before{left:94%}.jpui.label[data-arrowposition="93"]:before{left:93%}.jpui.label[data-arrowposition="92"]:before{left:92%}.jpui.label[data-arrowposition="91"]:before{left:91%}.jpui.label[data-arrowposition="90"]:before{left:90%}.jpui.label[data-arrowposition="89"]:before{left:89%}.jpui.label[data-arrowposition="88"]:before{left:88%}.jpui.label[data-arrowposition="87"]:before{left:87%}.jpui.label[data-arrowposition="86"]:before{left:86%}.jpui.label[data-arrowposition="85"]:before{left:85%}.jpui.label[data-arrowposition="84"]:before{left:84%}.jpui.label[data-arrowposition="83"]:before{left:83%}.jpui.label[data-arrowposition="82"]:before{left:82%}.jpui.label[data-arrowposition="81"]:before{left:81%}.jpui.label[data-arrowposition="80"]:before{left:80%}.jpui.label[data-arrowposition="79"]:before{left:79%}.jpui.label[data-arrowposition="78"]:before{left:78%}.jpui.label[data-arrowposition="77"]:before{left:77%}.jpui.label[data-arrowposition="76"]:before{left:76%}.jpui.label[data-arrowposition="75"]:before{left:75%}.jpui.label[data-arrowposition="74"]:before{left:74%}.jpui.label[data-arrowposition="73"]:before{left:73%}.jpui.label[data-arrowposition="72"]:before{left:72%}.jpui.label[data-arrowposition="71"]:before{left:71%}.jpui.label[data-arrowposition="70"]:before{left:70%}.jpui.label[data-arrowposition="69"]:before{left:69%}.jpui.label[data-arrowposition="68"]:before{left:68%}.jpui.label[data-arrowposition="67"]:before{left:67%}.jpui.label[data-arrowposition="66"]:before{left:66%}.jpui.label[data-arrowposition="65"]:before{left:65%}.jpui.label[data-arrowposition="64"]:before{left:64%}.jpui.label[data-arrowposition="63"]:before{left:63%}.jpui.label[data-arrowposition="62"]:before{left:62%}.jpui.label[data-arrowposition="61"]:before{left:61%}.jpui.label[data-arrowposition="60"]:before{left:60%}.jpui.label[data-arrowposition="59"]:before{left:59%}.jpui.label[data-arrowposition="58"]:before{left:58%}.jpui.label[data-arrowposition="57"]:before{left:57%}.jpui.label[data-arrowposition="56"]:before{left:56%}.jpui.label[data-arrowposition="55"]:before{left:55%}.jpui.label[data-arrowposition="54"]:before{left:54%}.jpui.label[data-arrowposition="53"]:before{left:53%}.jpui.label[data-arrowposition="52"]:before{left:52%}.jpui.label[data-arrowposition="51"]:before{left:51%}.jpui.label[data-arrowposition="50"]:before{left:50%}.jpui.label[data-arrowposition="49"]:before{left:49%}.jpui.label[data-arrowposition="48"]:before{left:48%}.jpui.label[data-arrowposition="47"]:before{left:47%}.jpui.label[data-arrowposition="46"]:before{left:46%}.jpui.label[data-arrowposition="45"]:before{left:45%}.jpui.label[data-arrowposition="44"]:before{left:44%}.jpui.label[data-arrowposition="43"]:before{left:43%}.jpui.label[data-arrowposition="42"]:before{left:42%}.jpui.label[data-arrowposition="41"]:before{left:41%}.jpui.label[data-arrowposition="40"]:before{left:40%}.jpui.label[data-arrowposition="39"]:before{left:39%}.jpui.label[data-arrowposition="38"]:before{left:38%}.jpui.label[data-arrowposition="37"]:before{left:37%}.jpui.label[data-arrowposition="36"]:before{left:36%}.jpui.label[data-arrowposition="35"]:before{left:35%}.jpui.label[data-arrowposition="34"]:before{left:34%}.jpui.label[data-arrowposition="33"]:before{left:33%}.jpui.label[data-arrowposition="32"]:before{left:32%}.jpui.label[data-arrowposition="31"]:before{left:31%}.jpui.label[data-arrowposition="30"]:before{left:30%}.jpui.label[data-arrowposition="29"]:before{left:29%}.jpui.label[data-arrowposition="28"]:before{left:28%}.jpui.label[data-arrowposition="27"]:before{left:27%}.jpui.label[data-arrowposition="26"]:before{left:26%}.jpui.label[data-arrowposition="25"]:before{left:25%}.jpui.label[data-arrowposition="24"]:before{left:24%}.jpui.label[data-arrowposition="23"]:before{left:23%}.jpui.label[data-arrowposition="22"]:before{left:22%}.jpui.label[data-arrowposition="21"]:before{left:21%}.jpui.label[data-arrowposition="20"]:before{left:20%}.jpui.label[data-arrowposition="19"]:before{left:19%}.jpui.label[data-arrowposition="18"]:before{left:18%}.jpui.label[data-arrowposition="17"]:before{left:17%}.jpui.label[data-arrowposition="16"]:before{left:16%}.jpui.label[data-arrowposition="15"]:before{left:15%}.jpui.label[data-arrowposition="14"]:before{left:14%}.jpui.label[data-arrowposition="13"]:before{left:13%}.jpui.label[data-arrowposition="12"]:before{left:12%}.jpui.label[data-arrowposition="11"]:before{left:11%}.jpui.label[data-arrowposition="10"]:before{left:10%}.jpui.label[data-arrowposition="9"]:before{left:9%}.jpui.label[data-arrowposition="8"]:before{left:8%}.jpui.label[data-arrowposition="7"]:before{left:7%}.jpui.label[data-arrowposition="6"]:before{left:6%}.jpui.label[data-arrowposition="5"]:before{left:5%}.jpui.label[data-arrowposition="4"]:before{left:4%}.jpui.label[data-arrowposition="3"]:before{left:3%}.jpui.label[data-arrowposition="2"]:before{left:2%}.jpui.label[data-arrowposition="1"]:before{left:1%}.jpui.label:first-child{margin-left:0}.jpui.label:last-child{margin-right:0}.jpui.label a{cursor:pointer;color:inherit;opacity:.8;-webkit-transition:.2s opacity ease;transition:.2s opacity ease}.jpui.label a:hover{opacity:1}.jpui.label .detail{display:inline-block;margin-left:.5em;font-weight:700;opacity:.8}.jpui.label .icon{width:auto}.jpui.label.disabled{opacity:.5}.jpui.label.visible{display:inline-block!important}.jpui.label.hidden{display:none!important}.jpui.label.pointing{position:relative}.jpui.label.pointing.attached{position:absolute}.jpui.label.pointing:before{position:absolute;content:"";width:.6em;height:.6em;background-image:none;-webkit-transform:rotate(45deg);-ms-transform:rotate(45deg);transform:rotate(45deg);z-index:2;-webkit-transition:background .1s linear;transition:background .1s linear;background-color:#ededed;border-color:#ededed;margin-left:-.3em}.jpui.label.pointing.up{margin-top:1em}.jpui.label.pointing.up:before{margin-left:-.3em}.jpui.label.pointing.down{margin-top:0;margin-bottom:1em}.jpui.label.pointing.down.noborder{border-radius:0}.jpui.label.pointing.down:before{margin-left:-.3em;top:auto;right:auto;bottom:-.4em;border-right-style:solid;border-bottom-style:solid;border-width:0 1px 1px 0}.jpui.label.info{color:#FFF!important;background-color:#126bc5!important;border:1px solid #126bc5!important}.jpui.label.info:before{background-color:#126bc5!important;border-color:#126bc5!important}.jpui.label.info.inverted{border:1px solid #126bc5!important;color:#126bc5!important;background-color:#FFF!important}.jpui.label.success{color:#FFF!important;background-color:#128842!important}.jpui.label.success:before{background-color:#128842!important;border-color:#128842!important}.jpui.label.success.inverted{border:1px solid #128842!important;color:#128842!important;background-color:#FFF!important}.jpui.label.warning{color:#FFF!important;background-color:#af4317!important}.jpui.label.warning:before{background-color:#af4317!important;border-color:#af4317!important}.jpui.label.warning.inverted{border:1px solid #af4317!important;color:#af4317!important;background-color:#FFF!important}.jpui.label.error{color:#FFF!important;background-color:#bf2155!important}.jpui.label.error:before{background-color:#bf2155!important;border-color:#bf2155!important}.jpui.label.error.inverted,.jpui.label.error.inverted:before{background-color:#FFF!important}.jpui.label.error.inverted{border:1px solid #bf2155!important;color:#bf2155!important}.jpui.label.floating{position:absolute;z-index:100;top:-1em;left:100%;margin:0 0 0 -1.5em!important}.jpui.label.floating.left{top:inherit;left:inherit;margin-left:15px!important;margin-top:-15px!important;padding:10px 24px 10px 10px}.jpui.label.small{font-size:.75rem}.jpui.label.large{font-size:.875rem}.jpui.label.x-large{font-size:1rem}.jpui.link.underline{text-decoration:underline}.jpui.link .start-icon{padding-right:5px;font-size:9px}.jpui.link .end-icon{padding-left:5px;font-size:9px}.jpui.link .pipe{font-size:20px;color:#ccc;font-weight:100;padding-left:16px;padding-right:16px}.jpui.list{margin:26px}.jpui.list ul{list-style:none;text-decoration:none;padding-left:0;margin:0}.jpui.list li a{color:#126bc5;text-decoration:none}.jpui.list .listContainer{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.jpui.list .title{border-bottom:1px dashed #bcbcbc;padding-bottom:2px;margin-bottom:10px}@media (max-width:768px){.jpui.list .labelContainer{text-align:left;margin-bottom:5px}}.jpui.menu{padding:0;border:0;display:table}.jpui.menu ul{list-style:none;display:table-row}.jpui.menu li{list-style:none;display:table-cell}.jpui.menu a{display:block;white-space:nowrap;text-decoration:none;padding:.25em 1em}.jpui.menu li a:hover{background:#58c1f8;color:#fff}.jpui.menu li.active a{background:#0a96e0;color:#fff}.jpui.navbar.vertical .listItem,.jpui.navbar.vertical ul li{background-color:#fff;color:#000}.jpui.menu a:hover{text-decoration:underline}.jpui.menu.vertical{display:block;border:none}.jpui.menu.vertical ul{display:block;padding:0}.jpui.modal{width:100%;height:100%;overflow-y:auto;text-align:left;position:fixed;left:0;top:0;display:block;padding:24px;background:#fff;opacity:.96;overflow:scroll;z-index:999999}.jpui.modal .dialog{position:relative}.jpui.modal .dialog.vertical-center{top:50%;-webkit-transform:translateY(-50%);-ms-transform:translateY(-50%);transform:translateY(-50%)}.jpui.modal .modalContent .additionalDialogContent,.jpui.modal .modalContent .dialogMessage,.jpui.modal .modalContent .dialogTitle{margin:0 0 24px;padding:0}@media (min-width:768px){.jpui.modal .modalContent .additionalDialogContent,.jpui.modal .modalContent .dialogMessage,.jpui.modal .modalContent .dialogTitle{margin-bottom:2rem}}@media print{.jpui.modal .dialog{position:absolute;top:0;left:0;transform:translateY()}.jpui.modal .dialog,.jpui.modal .dialog.vertical-center{-webkit-transform:translateY(0);-ms-transform:translateY()}.jpui.modal .dialog.vertical-center{transform:translateY()}}.jpui.navbar.vertical{background-color:#fff;height:100%}.jpui.navbar.vertical ul{margin:0;list-style:none;padding-left:0;height:auto;display:none;visibility:hidden}.jpui.navbar.vertical.category .bottom,.jpui.navbar.vertical.subcategory .bottom{width:100%;height:100%}.jpui.navbar.vertical ul.active,.jpui.navbar.vertical ul.open{display:block;visibility:visible}.jpui.navbar.vertical .clickable{cursor:pointer}@media (min-width:768px){.jpui.navbar.vertical.topLevel{padding-top:1em}}.jpui.navbar.vertical.topLevel>.listItem{font-size:2em;color:#666;background-color:#dbd5ca;width:100%;padding:.4em 1em;font-weight:lighter;margin-bottom:1em}.jpui.navbar.vertical.category .header-div{background-color:#ede9e3;padding:.4em 2em;margin-bottom:.5em;margin-top:1em}.jpui.navbar.vertical.category .header-div>.listItem{background-color:inherit;font-size:.875em;font-weight:600;color:#666;margin:0}.jpui.navbar.vertical.category .bottom>a{color:#717171;font-weight:400;font-size:1em;padding-left:2em;padding-top:.4375em;padding-bottom:.4375em;display:block;text-decoration:none}.jpui.navbar.vertical.category .bottom>a.active{border-left:.4em solid #0b6efd;padding-left:1.6em;color:#414042}.jpui.navbar.vertical.category .bottom>a:hover{background-color:#f3f0e9;color:#414042}.jpui.navbar.vertical.category .bottom>a:active{background-color:#0b6efd;color:#fff}.jpui.navbar.vertical.subcategory>.listItem{padding:.4375em 2em;color:#717171}.jpui.navbar.vertical.subcategory>.listItem:hover{background-color:#dbd5ca}.jpui.navbar.vertical.subcategory .bottom>a{color:#717171;font-weight:400;font-size:1em;padding-left:3em;padding-top:.4375em;padding-bottom:.4375em;display:block;text-decoration:none}.jpui.navbar.vertical.subcategory .bottom>a.active{border-left:.4em solid #0b6efd;padding-left:2.6em;color:#414042}.jpui.navbar.vertical.subcategory .bottom>a:hover{background-color:#f3f0e9;color:#414042}.jpui.navbar.vertical.subcategory .bottom>a:active{background-color:#0b6efd;color:#fff}.jpui.navbar.vertical.dark{background-color:#25201c;color:#fff}.jpui.navbar.vertical.dark :focus{background-color:#3e3835;color:#ccc;outline:#959595 dashed 1px}.jpui.navbar.vertical.dark.topLevel{background-color:#25201c;color:#fff;padding-top:0}.jpui.navbar.vertical.dark ul.category{padding-bottom:0}.jpui.navbar.vertical.dark ul.category li .bottom{color:#fff;background-color:#3e3835;border-bottom:1px solid #25201c}.jpui.navbar.vertical.dark ul.category li .bottom a{color:#fff}.jpui.navbar.vertical.dark ul.category li .bottom a.active{color:#fff;background-color:#3e3835}.jpui.navbar.vertical.dark ul.category li .bottom a:focus{outline:#959595 dashed 1px}.jpui.navbar.vertical.dark ul.category li .bottom a:hover{color:#fff;background-color:#56504d}.jpui.navbar.vertical.dark ul.category li .bottom a:active{color:#fff;background-color:#0b6efd}.jpui.navbar.vertical.dark .category .header-div{background-color:#25201c;margin:0;padding:.5em 2em}.jpui.navbar.vertical.dark .category .header-div>.listItem{color:#CCC;background-color:#25201c;font-weight:400;font-size:.85em}.jpui.navbar.vertical.dark .subcategory{color:#fff;background-color:#3e3835}.jpui.navbar.vertical.dark .subcategory:hover{color:#fff;background-color:#56504d}.jpui.navbar.vertical.dark .subcategory:active{background-color:#0b6efd}.jpui.navbar.vertical.dark .subcategory.open{border-bottom:none}.jpui.navbar.vertical.dark .subcategory.listItem{border-bottom:1px solid #25201c}.jpui.navbar.vertical.horizontal{width:100%}.jpui.navbar.vertical.horizontal.topLevel{border:1px solid #000;position:relative;padding-top:0;display:block;width:100%;background-color:#FFF}.jpui.navbar.vertical.horizontal.topLevel .listItem{background-color:inherit}.jpui.navbar.vertical.horizontal.topLevel>ul{height:52px}.jpui.navbar.vertical.horizontal.topLevel>ul>li{height:52px;display:inline-block}.jpui.navbar.vertical.horizontal.topLevel>ul>li::after{font-size:30px;color:#717171;content:"\007c";padding-left:16px;padding-right:16px}.jpui.navbar.vertical.horizontal.topLevel>ul>li:last-child::after,.jpui.progress.bar.animate:before{content:''}.jpui.navbar.vertical.horizontal.topLevel>ul>li:last-child{padding-right:0}.jpui.navbar.vertical.horizontal .category{display:inline-block;vertical-align:top;width:inherit;position:relative}.jpui.navbar.vertical.horizontal .category ul{width:inherit}.jpui.navbar.vertical.horizontal .category ul li{display:none}.jpui.navbar.vertical.horizontal .category:hover ul.category{border:1px solid #000;position:absolute;z-index:9999;display:block;visibility:visible;width:250px;margin-left:10px}.jpui.panel.primary .footer,.jpui.panel.primary .header{color:#333;border-left:1px solid #DDD;border-right:1px solid #DDD}.jpui.navbar.vertical.horizontal .category:hover ul.category li{display:block}.jpui.navbar.vertical.horizontal .category>.listItem{display:block;padding:16px 20px;font-size:18px;height:100%;margin:0}.jpui.navbar.vertical.horizontal .category>.listItem.active{border-top:5px solid green;padding-top:11px}.jpui.panel.primary{margin:1em 0}.jpui.panel.primary .header{background:#F5F5F5;border-top:1px solid #DDD;padding:1em}.jpui.panel.primary .body{background:#FFF;color:#333;font-size:1em;padding:1em;border:1px solid #DDD}.jpui.panel.primary .footer{background:#F5F5F5;border-bottom:1px solid #DDD;padding:1em}.jpui.panel.secondary .footer,.jpui.panel.secondary .header{border-left:1px solid #428bca;border-right:1px solid #428bca;padding:1em}.jpui.panel.secondary{background-color:transparent!important}.jpui.panel.secondary .header{background:#428bca;color:#fff;border-top:1px solid #428bca}.jpui.panel.secondary .body{background:#FFF;color:#333;font-size:1em;padding:1em;border:1px solid #428bca}.jpui.panel.secondary .footer{border-bottom:1px solid #428bca;background:#428bca;color:#fff}.jpui.panel.success .footer,.jpui.panel.success .header{border-left:1px solid #48960b;border-right:1px solid #48960b;padding:1em}.jpui.panel.success{background-color:transparent!important}.jpui.panel.success .header{background:#48960b;color:#fff;border-top:1px solid #48960b}.jpui.panel.success .body{background:#FFF;color:#333;font-size:1em;padding:1em;border:1px solid #48960b}.jpui.panel.success .footer{border-bottom:1px solid #48960b;background:#48960b;color:#fff}.jpui.panel.error .footer,.jpui.panel.error .header{border-left:1px solid #df0209;border-right:1px solid #df0209;padding:1em}.jpui.panel.error{background-color:transparent!important}.jpui.panel.error .header{background:#df0209;color:#fff;border-top:1px solid #df0209}.jpui.panel.error .body{background:#FFF;color:#333;font-size:1em;padding:1em;border:1px solid #df0209}.jpui.panel.error .footer{border-bottom:1px solid #df0209;background:#df0209;color:#fff}.jpui.segment.active .amount,.jpui.segment:hover .amount{color:#0a4386}.jpui.panel.bodyspace{padding:0}.jpui.panel .table>tbody>tr:nth-child(even){background-color:#f8f8f8}.jpui.progress.bar{position:relative;height:.375em;margin:.75em 0;background-color:#2ca853}@media (max-width:768px){.jpui.progress.bar{margin:.5625em 0}}.jpui.progress.bar.animate{background-color:#ccc;-moz-animation:animateDone .5s normal forwards ease-in-out;-moz-animation-delay:1.6s;-webkit-animation:animateDone .5s normal forwards ease-in-out;animation:animateDone .5s normal forwards ease-in-out;-webkit-animation-delay:1.6s;animation-delay:1.6s}.jpui.progress.bar.animate:before{position:absolute;background-color:#2ca853;height:.375em;-webkit-animation:animateProgress 1.25s normal forwards ease-in-out;animation:animateProgress 1.25s normal forwards ease-in-out}.jpui.progress.circles,.jpui.progress.rectangles{display:inline-block;padding:0;margin-right:.375em;background-color:#fff}.jpui.progress.bar.animate.persist{-webkit-animation:none;animation:none}@-webkit-keyframes animateProgress{from{width:0}to{width:100%}}@keyframes animateProgress{from{width:0}to{width:100%}}@-webkit-keyframes animateDone{to{opacity:0}}@keyframes animateDone{to{opacity:0}}.jpui.progress.circles{border-radius:50%;border:.125em solid #919191;height:.625em;width:.625em}.jpui.progress.circles.active{border-color:#0b6efd;border-width:.313em}.jpui.progress.rectangles{border:1px solid #919191;height:.5em;width:8em}.jpui.progress.rectangles.active{border-color:#0b6efd;border-width:.3em}.jpui.radiobutton input[type=radio]{font-size:0!important;width:0;height:1px!important;position:absolute!important;overflow:hidden!important;z-index:-1000!important;left:-20000px!important}.jpui.radiobutton input[type=radio]:focus+label>div:first-child{outline:dotted 1px}.jpui.radiobutton input[type=radio]+label>div:first-child{border:1px solid #ccc;border-radius:30px;background:#fff;box-shadow:0 0 2px 0 rgba(102,102,102,.3);width:20px;height:20px;display:inline-block}.jpui.radiobutton input[type=radio]+label>div:first-child>div{width:10px;border:0;outline:0;border-radius:30px;margin:.25em 0 0 .25em}.jpui.radiobutton input[type=radio]:checked+label>div:first-child>div{background:#0b6efd;border-color:#0b6efd;border-style:solid;border-width:5px}.jpui.radiobutton .radiobutton-label{position:relative;bottom:3px}.jpui.radiobutton .yield{display:inline-block}.jpui.radiobutton input[type=radio]+label.alternate{position:relative;padding-left:30px;cursor:pointer}.jpui.radiobutton input[type=radio]+label.alternate:before{display:inline-block;position:absolute;content:"";top:0;left:0;width:20px;height:20px;border-radius:50%;background:#fff;border:1px solid #959595;box-shadow:0 0 2px 0 rgba(102,102,102,.3);vertical-align:middle}.jpui.radiobutton input[type=radio]+label.alternate:after{display:inline-block;content:"";position:absolute;top:0;left:0;width:12px;height:12px;border-radius:50%;margin-top:5px;margin-left:5px}.jpui.radiobutton input[type=radio]:not(:checked)+label.alternate:after{background:#fff;border:1px solid #959595;margin-top:4px;margin-left:4px;width:12px;height:12px}.jpui.radiobutton input[type=radio]:checked+label.alternate:after{background:#0b6efd}.jpui.radiobutton input[type=radio]:focus+label.alternate:before{box-shadow:0 0 3pt 2pt rgba(11,110,253,.5)}.jpui.radiobutton input[type=radio]:disabled+label.alternate:before{background:#fff}.jpui.radiobutton input[type=radio]:disabled+label.alternate:after{background:#959595}.jpui.radiobutton input[type=radio]:disabled+label.alternate>div:first-child>div{background:#fff;border-color:#959595}.jpui.segment{border-top:5px transparent solid;padding-top:1em;padding-bottom:1em;margin-bottom:1em;background-color:#F9F6F3;-webkit-transition:opacity .25s ease-in-out;transition:opacity .25s ease-in-out;position:relative}.jpui.segment:focus{outline:#717171 dashed 1px}.jpui.segment:focus.onDark:focus{outline:#959595 dashed 1px}.jpui.segment:focus.onLight:focus{outline:#717171 dashed 1px}.jpui.searchBox .search-bar-input:focus,.jpui.spinner:focus{outline:0}.jpui.segment:hover{background:#FFF}.jpui.segment.active{background:#FFF;border-top:5px #0a4386 solid;transition:border-top-color .25s,background-color .25s;box-shadow:0 2px 3px 0 rgba(0,0,0,.28)}.jpui.segment.active,.jpui.segment:not(.active){-webkit-transition:border-top-color .25s,background-color .25s}.jpui.segment:not(.active){transition:border-top-color .25s,background-color .25s}.jpui.segment .tileTop{margin-bottom:32px}@media (min-width:768px){.jpui.segment .tileTop{margin-bottom:24px}}@media (min-width:992px){.jpui.segment .tileTop{margin-bottom:32px}}.jpui.segment .tileHeading{padding:0;margin:0;display:inline-block;font-size:1em}.jpui.segment .title{font-size:1.125rem;font-weight:400;color:#414042;letter-spacing:0;text-decoration:none}.jpui.segment .subtitle{font-size:.875rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none;padding:0;margin:5px 0 0 5px;display:inline-block}.jpui.segment .tileLogoContainer{margin-top:12px}.jpui.segment .tileValue{text-align:right}.jpui.segment .amount{font-size:1.875rem;font-weight:300;color:#666;letter-spacing:0;text-decoration:none}@media screen and (min-width:768px){.jpui.segment .amount{font-size:1.5rem}}@media screen and (min-width:992px){.jpui.segment .amount{font-size:1.875rem}}.jpui.segment .message{color:#666;font-size:.875em}@media (min-width:768px){.jpui.segment .message{font-size:.75em}}@media (min-width:992px){.jpui.segment .message{font-size:.875em}}.jpui.segment .icon.button{position:absolute;border:1px solid #C6C6C6;color:#004566;padding:.2em .8em 0;font-size:2.5em;background-color:#FFF;border-radius:.25em;-moz-box-sizing:border-box;box-sizing:border-box;cursor:pointer;top:1em;right:1em}.jpui.segment .icon.button:after{visibility:hidden;display:block;font-size:0;content:" ";clear:both;height:0}.jpui.segment .medium.simple.text.button{width:100%;display:inline-block;border:1px solid #CCC;color:#666;font-size:2em;padding:2em;margin:1em 0;-moz-box-sizing:border-box;box-sizing:border-box;cursor:pointer}.jpui.segment.warning{color:inherit!important;background-color:inherit!important}.jpui.segment.warning .amount{color:#f15a24}.jpui.segment .details{height:0;overflow:hidden;margin:0 -2em}.jpui.segment .details .properties{margin:.25em}.jpui.segment .details .properties ul{max-width:40em;padding:0;overflow-x:hidden;list-style:none}.jpui.segment .details .properties ul li{margin-bottom:.75em}.jpui.segment .details .properties ul li:before{float:left;width:0;white-space:nowrap;content:". . . . . . . . . . . . . . . . . . . . " ". . . . . . . . . . . . . . . . . . . . " ". . . . . . . . . . . . . . . . . . . . " ". . . . . . . . . . . . . . . . . . . . "}.jpui.segment .details .properties ul span:first-child{padding-right:.33em;background:#fff}.jpui.segment .details .properties ul span+span{float:right;padding-left:.33em;background:#fff}.jpui.segment .details .segment{opacity:1;margin:20px -15px 0;border:none;border-top:1px dashed #999;padding-bottom:0;color:#999;padding-left:15px;padding-right:15px}.jpui.segment .details .segment:after{content:'';display:block;height:0;clear:both}.jpui.segment .details .segment.stacked .data{display:block;padding:0 0 0 1.5em;font-size:1.5em;text-align:left}.jpui.segment .details .segment .data,.jpui.segment .details .segment .title{font-size:2em;padding:1em 1em 0;display:block}.jpui.segment .details .segment .data{text-align:right}.jpui.segment .details .segment .link{display:block;width:100%;text-align:center;padding:1em 0 0;font-size:2em}.jpui.segment .details .segment .link a{text-decoration:none;color:#214e75}@media screen{.jpui.select select{-webkit-appearance:none;-moz-appearance:none;text-indent:.01px;text-overflow:'';z-index:1;width:100%;background:#fff;border:1px solid #ccc;border-radius:0;padding:.5em 2.5em .5em .5em}}@-moz-document url-prefix(){select{-moz-appearance:none;border:1px solid #ccc;height:40px;width:500px;padding:6px 12px}.selectwrap{position:relative}.selectwrap:after{content:"";text-align:center;line-height:32px;position:absolute;width:32px;height:38px;background:#fff;right:1px;top:1px;pointer-events:none}}.jpui.select select:-moz-focusring{color:transparent;text-shadow:0 0 0 #0D5885}.jpui.select select::-ms-expand{display:none}.jpui.select .wrap{position:relative;display:inline-table;vertical-align:middle;width:100%}.jpui.select .wrap .input,.jpui.spinner{display:inline-block}.jpui.select .wrap .input-icon{position:absolute;top:0;width:auto;font-size:1em;padding:.5em .75em}.jpui.select .wrap.left .input-icon{left:0;padding:.91em .75em}.jpui.select .wrap.left .input{padding-left:1.75em}.jpui.select .wrap.right .input-icon{right:0;width:auto;padding:.91em .75em}.jpui.select .wrap.right .input{padding-right:2.275em}.jpui.select .wrap.right span{right:1px;top:1px;height:38px;background:0 0}.jpui.select .icon{position:relative;top:3px}.jpui.simple.table{background-color:transparent}.jpui.simple.table caption{text-align:left;font-size:1.5em;font-weight:300;padding:0 .5em;color:#5a595b}.jpui.simple.table td,.jpui.simple.table th{padding:.625em 0;text-align:right}.jpui.simple.table td:first-child,.jpui.simple.table th:first-child{text-align:left}.jpui.simple.table td.sortable>span:after,.jpui.simple.table th.sortable>span:after{content:"";margin:0 .3em}.jpui.simple.table td.sortable.ascending>span:after,.jpui.simple.table th.sortable.ascending>span:after{content:"icon font for down arrow"}.jpui.simple.table td.sortable.descending>span:after,.jpui.simple.table th.sortable.descending>span:after{content:"icon font for up arrow"}.jpui.simple.table td{padding:1.143em 0;border-bottom:1px solid #ccc}.jpui.simple.table th{border-top:1px solid #ccc}.jpui.simple.table th .icon{color:#ccc;font-size:.8em}.jpui.simple.table th.active .icon{color:#0b6efd}.jpui.spinner{overflow:hidden}.jpui.spinner,.jpui.spinner canvas{width:48px;height:48px}@media (max-width:992px){.jpui.spinner,.jpui.spinner canvas{width:38px;height:38px}}@media (max-width:767px){.jpui.simple.table td:first-child{text-align:right;border-top:1px solid #ccc}.jpui.simple.table td,.jpui.simple.table tr{padding:.313em}.jpui.simple.table tbody>tr>td{border-bottom:none}.jpui.simple.table td:before{color:#717171}.jpui.spinner,.jpui.spinner canvas{width:28px;height:28px}}.jpui.searchBox .iconwrap a{color:#979898;text-decoration:none;font-size:20px}.jpui.searchBox .search-bar{width:100%;position:relative;display:inline-block;border-radius:8px;box-shadow:0 2px 3px 0 rgba(0,0,0,.28);border:1px solid silver;background-color:#fff;padding:0}.jpui.searchBox .searchicon{float:left;position:absolute;margin-left:0;margin-top:7px}.jpui.searchBox .closeicon{float:right;position:absolute;right:-8px;top:7px}.jpui.searchBox .search-box{margin:0 15px;position:relative}.jpui.searchBox .search-bar-input{height:38px;padding:0 25px;border-top:none;border-left:none;border-right:none;width:100%;-moz-box-sizing:border-box;box-sizing:border-box}.jpui.searchBox .search-bar-border{border-bottom:4px solid #ccc}.jpui.searchBox .search-helper{position:absolute;top:8px;left:27px;margin-bottom:-22px;padding-left:15px}.jpui.searchBox .search-bar>ul{display:none;list-style:none;padding-left:0;max-height:300px;overflow-y:auto;visibility:visible!important}.jpui.searchBox li{min-height:44px;padding:10px 15px;line-height:1.5;cursor:default}.jpui.searchBox li:focus,.jpui.searchBox li:hover{background-color:#f3f0e9!important;color:#414042!important}@media (min-width:768px){.jpui.searchBox .jpui.label{min-width:175px;max-width:350px}}@media (min-width:992px){.jpui.searchBox .jpui.label{min-width:194px;max-width:388px}}.jpui.styledselect{font-size:1em;clear:both}.jpui.styledselect .iconwrap .icon{margin-top:4px;cursor:pointer}.jpui.styledselect .list-container{position:relative;margin-top:5px}.jpui.styledselect .list{display:none;list-style:none;border:1px solid rgba(0,0,0,.17);box-shadow:3px 3px 6px #ccc;padding:0;margin:0;background:#fff;z-index:999;text-align:left;position:absolute;width:100%}.jpui.styledselect .option{padding:10px .5em;cursor:pointer;overflow:auto;width:100%}.jpui.styledselect .option.disabled{color:#ccc}.jpui.styledselect .option:focus,.jpui.styledselect .option:hover{background:#f3f0e9;color:#656565}.jpui.styledselect .option:focus{outline:#717171 dashed 1px}.jpui.styledselect .option.is-pressed:focus{color:#fff;background:#0092ff}.jpui.styledselect .option.active{padding-left:0;border-left:.5em solid #0092ff}.jpui.styledselect .option.active span{padding-left:1em}.jpui.styledselect.show .list{display:block}.jpui.styledselect .wrap{margin-top:0!important;position:relative;display:inline-table;vertical-align:middle;width:100%}.jpui.styledselect .wrap .input-icon{position:absolute;top:0;width:auto;font-size:1em;padding:.5em .75em}.jpui.styledselect .wrap .input{display:inline-block}.jpui.styledselect .wrap.left .input-icon{left:0;padding:.91em .75em}.jpui.styledselect .wrap.left .input{padding-left:1.75em}.jpui.styledselect .wrap.right .input-icon{right:0;width:auto;padding:.91em .75em}.jpui.styledselect .wrap.right .input{padding-right:2.275em}.jpui.styledselect .selectClassic{-webkit-appearance:none;-moz-appearance:none;text-indent:.01px;text-overflow:'';z-index:1;width:100%;background:#fff;border:1px solid #a6a6a6;border-radius:0;padding:.5em 2.5em .5em .5em}.jpui.styledselect .selectClassic:-moz-focusring{color:transparent;text-shadow:0 0 0 #0D5885}.jpui.styledselect .selectClassic .wrap{position:relative;display:inline-table;vertical-align:middle;width:100%}.jpui.styledselect .selectClassic .wrap .input-icon{position:absolute;top:0;width:auto;font-size:1em;padding:.5em .75em}.jpui.styledselect .selectClassic .wrap .input{display:inline-block}.jpui.styledselect .selectClassic .wrap.left .input-icon{left:0;padding:.91em .75em}.jpui.styledselect .selectClassic .wrap.left .input{padding-left:1.75em}.jpui.styledselect .selectClassic .wrap.right .input-icon{right:0;width:auto;padding:.91em .75em}.jpui.styledselect .selectClassic .wrap.right .input{padding-right:2.275em}.jpui.styledselect .selectClassic .wrap.right span{right:1px;top:1px;height:38px;background:0 0}.jpui.styledselect .selectStyled,.jpui.styledselect .selectStyledSelectOverride{height:.063em!important;width:.063em!important}.jpui.styledselect .selectClassic .icon{position:relative;top:3px}.jpui.styledselect .selectClassic:focus{outline:#717171 solid 1px;border:1px solid #717171}.jpui.styledselect .selectClassic::-ms-expand{display:none}.jpui.styledselect .selectStyled{position:absolute!important;clip:rect(.063em .063em .063em .063em);clip:rect(.063em,.063em,.063em,.063em);padding:0!important;border:0!important;overflow:hidden;display:none}.jpui.styledselect .input{line-height:1.4;height:2.5em;margin-bottom:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;background-color:#fff}.jpui.styledselect.edit .input{background-color:#ede9e3}.jpui.styledselect.edit .input:focus{background-color:#fff}.jpui.styledselect .icon{float:right;margin-top:.25em}.jpui.styledselect .list{margin-top:0!important}.jpui.styledselect .primary{line-height:24px}.jpui.styledselect .secondary{float:right;padding-left:1em;line-height:24px}.jpui.styledselect .styledSelectSeparator{border-bottom:.063em solid #ccc}.jpui.styledselect .disabled{color:#bcbcbc;background:#fff;border:1px solid #ccc}.jpui.styledselect .disabledIcon{color:#bcbcbc}.jpui.styledselect .isSelected{background-color:#ededed!important;outline:#717171 dashed 1px!important}.jpui.styledselect .js-input{display:inline-block}.jpui.styledselect .disabledOption{cursor:default;color:#bcbcbc;background:#fff}.jpui.styledselect .disabledOption:focus{color:#bcbcbc;background:#f4f1ea}.jpui.styledselect .disabledOption:hover{color:#bcbcbc;background:#fff}.jpui.styledselect .displayNone{display:none}.jpui.slideshow .slideshow-modal{background:rgba(0,0,0,.8)}.jpui.slideshow .slideshow-modal .dialog{max-width:760px;min-width:290px;padding:0;width:100%}.jpui.slideshow .gallery{margin:0 auto;padding:60px 0;position:relative;width:90%}.jpui.slideshow .gallery .main-gallery-img{display:block;height:auto;margin:0;padding:0;width:100%}.jpui.slideshow .main-gallery{position:relative;width:100%;margin:0 auto}.jpui.slideshow .item{display:none;left:0;margin:0;position:absolute;top:0;width:100%}.jpui.slideshow .image-container{position:relative}.jpui.slideshow .slideshow-closeLink{position:relative;right:-98%}.jpui.slideshow .slideshow-closeIcon{color:#fff;-webkit-filter:drop-shadow(3px 3px 3px rgba(0, 0, 0, .8));filter:drop-shadow(3px 3px 3px rgba(0, 0, 0, .8));font-size:14px}.jpui.slideshow .nav-icon-link,.jpui.slideshow .nav-icon-link:active,.jpui.slideshow .nav-icon-link:hover,.jpui.slideshow .nav-icon-link:visited{color:#fff;-webkit-filter:drop-shadow(1px 1px 5px rgba(0, 0, 0, .8));filter:drop-shadow(1px 1px 5px rgba(0, 0, 0, .8));font-size:4.2em;margin-top:-.8em;position:absolute;top:50%}.jpui.slideshow .nav-icon-link.right,.jpui.slideshow .nav-icon-link:active.right,.jpui.slideshow .nav-icon-link:hover.right,.jpui.slideshow .nav-icon-link:visited.right{right:-.2em}.jpui.slideshow .nav-icon-link.left,.jpui.slideshow .nav-icon-link:active.left,.jpui.slideshow .nav-icon-link:hover.left,.jpui.slideshow .nav-icon-link:visited.left{left:-.2em}.jpui.slideshow .slide-counter{color:#128842;font-size:12px;position:absolute;right:10px;top:5px}.jpui.slideshow .slideshow-content{background:#fff;margin:0 auto;padding:30px 25px 25px;position:relative}.jpui.slideshow .slide-header{color:#414042;font-size:18px;line-height:22px;margin:0;padding-bottom:20px}.jpui.slideshow .slide-content p{color:#717171;font-size:14px;line-height:20px}.jpui.slideshow .item.focus-slide{display:block;position:relative}@media (min-width:768px){.jpui.slideshow .nav-icon-link,.jpui.slideshow .nav-icon-link:active,.jpui.slideshow .nav-icon-link:hover,.jpui.slideshow .nav-icon-link:visited{font-size:4.2em}.jpui.slideshow .slideshow-content{padding:24px 64px}.jpui.slideshow .slideshow-closeLink{right:-100%}.jpui.slideshow .slideshow-closeIcon{font-size:20px}}@media (min-width:1200px){.jpui.slideshow .nav-icon-link.left,.jpui.slideshow .nav-icon-link:active.left,.jpui.slideshow .nav-icon-link:hover.left,.jpui.slideshow .nav-icon-link:visited.left{left:-1.2em}.jpui.slideshow .nav-icon-link.right,.jpui.slideshow .nav-icon-link:active.right,.jpui.slideshow .nav-icon-link:hover.right,.jpui.slideshow .nav-icon-link:visited.right{right:-1.2em}}.jpui.table{border-spacing:0;width:100%}.jpui.table>caption>span,.jpui.table>caption>span a,.jpui.table>caption>span a:active,.jpui.table>caption>span a:focus,.jpui.table>caption>span a:hover,.jpui.table>caption>span a:link,.jpui.table>caption>span a:visited{position:absolute!important;clip:rect(1px 1px 1px 1px);clip:rect(1px,1px,1px,1px);padding:0!important;border:0!important;height:1px!important;width:1px!important;overflow:hidden}@media (max-width:767px){.jpui.table thead tr{position:absolute;top:-9999px;left:-9999px}.jpui.table tbody>tr>td{text-align:right}.jpui.table td,.jpui.table tr{display:block}.jpui.table td:before{content:attr(data-th) '';display:block;float:left;text-align:left}}.jpui.tabs ul{display:inline-block;list-style:none}.jpui.tabs ul li{display:inline;padding:6px 6px 6px 16px;margin-right:4px;border-bottom:none;border-left:1px #ccc solid}.jpui.tabs ul li:first-child{border:none}.jpui.tabs ul li a{text-decoration:none;padding:3px}.jpui.tabs ul li a.active{border-top:4px solid #0092ff;padding-top:1px}.jpui.tabs .tabContainer{margin-top:10px;margin-left:10px}.jpui.tabs span{margin:20px 10px 10px 20px;display:block}.jpui.tabs p{margin-left:20px}.jpui.textfield label{display:block;height:1.5em}.jpui.textfield.horizontal{width:100%;display:inline-block}.jpui.textfield.horizontal label{color:#3D3734;font-size:1em;width:32.75%;display:inline-block;text-align:right;padding:.875em 0}.jpui.textfield.horizontal span{float:right;width:65%;display:inline-block}.jpui.textfield.error{color:#BF2155}.jpui.textfield.error input{border-color:#BF2155}.jpui.textfield.error :focus{box-shadow:inset 0 0 .5em #BF2155,0 0 .5em #BF2155}.jpui.toggleswitch .toggleswitch-label{color:#717171;position:relative;bottom:.5em;float:left;margin-right:.563em}.jpui.toggleswitch .toggle-switch{width:2em;height:.625em;position:relative;float:left}.jpui.toggleswitch .toggle-switch input[type=checkbox]{position:absolute!important;clip:rect(1px 1px 1px 1px);clip:rect(1px,1px,1px,1px);padding:0!important;border:0!important;height:1px!important;width:1px!important;overflow:hidden}.jpui.toggleswitch .toggle-switch input[type=checkbox]:focus+label div i{box-shadow:0 0 .125em .0625em #717171;Opacity:40%}.jpui.toggleswitch .toggle-switch input[type=checkbox]+label div{width:100%;height:100%;float:right;border-radius:1.35em;position:absolute;left:0;bottom:0;font-weight:none;cursor:pointer;z-index:1;top:0;background:#959595;border:.001em solid #959595;-webkit-transition:all 100ms ease-in;transition:all 100ms ease-in;-webkit-touch-callout:none;-webkit-user-select:none;-khtml-user-select:none;-moz-user-select:none;-ms-user-select:none;user-select:none}.jpui.toggleswitch .toggle-switch input[type=checkbox]+label div i{height:1.1em;width:1.1em;bottom:1.6em;position:relative;margin-left:-.12em;margin-right:-.12em;border-radius:.7em;float:left;border:.001em solid #bcbcbc;background-color:#bcbcbc}.jpui.toggleswitch .toggle-switch input[type=checkbox]+label div:before{content:attr(data-off);position:relative;bottom:.45em;left:2.5em}.jpui.toggleswitch .toggle-switch input[type=checkbox]:checked+label div:before{content:attr(data-on);position:relative;bottom:.45em;left:2.5em}.jpui.toggleswitch .toggle-switch input[type=checkbox]:checked+label div i{float:right;background:#2ca853;border:.001em solid #2ca853}.jpui.toggleswitch .toggle-switch input[type=checkbox]:disabled+label div{background:#ccc;border:.001em solid #ccc}.jpui.toggleswitch .toggle-switch input[type=checkbox]:disabled+label div i{background:#ededed;border:.001em solid #ededed}.jpui.tooltip{display:inline-block}.jpui.tooltip.trigger{color:#666;font-size:13px}.jpui.tooltip .close{position:absolute;right:5px;top:5px;display:none;text-decoration:none;font-size:12px}.jpui.tooltip .jpui.label,.jpui.tooltip em,.jpui.tooltip li,.jpui.tooltip p,.jpui.tooltip strong{color:#666;font-size:14px}.jpui.tooltip .close .icon{position:static}.jpui.tooltip .body-container{position:absolute;display:none;visibility:hidden;min-width:194px;max-width:388px}.jpui.tooltip .body,.jpui.wrap{position:relative}@media (max-width:992px){.jpui.tooltip .body-container{min-width:175px;max-width:350px}}@media (max-width:768px){.jpui.tooltip .body-container{min-width:144px;max-width:288px}}.jpui.tooltip .tooltip-content{margin-top:5px}.jpui.tooltip .jpui.label.pointing,.jpui.tooltip .jpui.label.pointing.below,.jpui.tooltip .jpui.label.pointing.left,.jpui.tooltip .jpui.label.pointing.right{margin:0}.jpui.tooltip ul{padding-left:1.5em}.jpui.tooltip .jpui.label{padding:12px 36px 12px 16px;visibility:visible;display:block;background-color:#e6e5de;border:2px solid #e0ded4;font-weight:400;width:100%;z-index:99999;box-shadow:0 0 20px 2px rgba(0,0,0,.1)}.jpui.tooltip .jpui.label.pointing.tooltip-inverted{color:#fff;border:2px solid #414042;background-color:#414042}.jpui.tooltip .jpui.label.pointing.tooltip-inverted:before{background-color:#414042;border:none}.jpui.tooltip .jpui.label.pointing.tooltip-inverted:after{position:relative;top:.05em;left:.04em}.jpui.tooltip .jpui.label.pointing:before{background-color:#e6e5de;border-left:2px solid #e0ded4;border-top:2px solid #e0ded4;border-right:none;border-bottom:none;top:-6px;left:30px}.jpui.tooltip .jpui.label.pointing.left:before{left:-2px;top:50%;border-bottom:2px solid #e0ded4;border-left:2px solid #e0ded4;border-top:none;border-right:none}.jpui.tooltip .jpui.label.pointing.right:before{left:auto;top:50%;right:-6px;border-top:2px solid #e0ded4;border-right:2px solid #e0ded4;border-left:none;border-bottom:none}.jpui.tooltip .jpui.label.pointing.below:before{top:auto;bottom:-7px;border-top:none;border-right:2px solid #e0ded4;border-bottom:2px solid #e0ded4;border-left:none}.jpui.tooltip.flip-up.flip-left .jpui.label.pointing.below:before{left:auto;right:15px}.jpui.tooltip.flip-up.flip-right .jpui.label.pointing:before{left:15px}.jpui.tooltip.click-and-stick .body-container{display:block!important}.jpui.tooltip.click-and-stick .close{display:block}@media (min-width:768px){.jpui.tooltip .jpui.label{min-width:175px;max-width:350px}}.jpui.tooltip-module{display:inline-block}.jpui.vertical.menu{font-size:1rem;font-family:'Open Sans',Arial,Helvetica,sans-serif}.jpui.vertical.menu ul{padding:0;margin:0;-webkit-transition:height 1s ease;transition:height 1s ease}.jpui.vertical.menu ul li{display:block;font-size:.875em;color:#666;background-color:#26201c;cursor:pointer;border-bottom:1px #3d3734 solid;overflow:hidden}.jpui.vertical.menu ul li a{display:block;text-decoration:none;color:#CCC;padding:15px 0 16px 26px;border-left:4px solid #26201C}.jpui.vertical.menu ul li ul,.jpui.vertical.menu ul li ul ul,.jpui.vertical.menu ul li ul ul ul{display:none}.jpui.vertical.menu ul li.active ul{display:block}.jpui.vertical.menu ul li.active ul li a{color:#666;background-color:#26201c}.jpui.vertical.menu ul li.active ul ul{display:none}.jpui.vertical.menu ul li:hover{background-color:#3d3734}.jpui.vertical.menu ul li:hover a{border-left:4px solid #3d3734}.jpui.vertical.menu .no-bottomborder{border-bottom:none!important}.jpui.wrap{display:inline-table;vertical-align:middle;width:100%}.jpui.icon,.jpui.wrap .input{display:inline-block}.jpui.wrap .input-icon{position:absolute;top:0;width:auto;font-size:1em;padding:.5em .75em}.jpui.wrap.left .input-icon{left:0;padding:.91em .75em}.jpui.wrap.left .input{padding-left:1.75em}.jpui.wrap.right .input-icon{right:0;width:auto;padding:.91em .75em}.jpui.wrap.right .input{padding-right:2.275em}.jpui.icon{font-style:normal;font-weight:400;font-variant:normal;line-height:1;text-decoration:none;-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;padding:0;color:inherit;font-size:1em;font-family:dcefont}@font-face{font-family:dcefont;src:url(../assets/fonts/dcefont.eot);src:url(../assets/fonts/dcefont.eot?#iefix) format('embedded-opentype'),url(../assets/fonts/dcefont.woff) format('woff'),url(../assets/fonts/dcefont.ttf) format('truetype'),url(../assets/fonts/dcefont.svg#dcefont) format('svg');font-weight:"normal";font-style:"normal"}.jpui.icon.atm:after{content:"\f101"}.jpui.icon.bell:after{content:"\f110"}.jpui.icon.branch:after{content:"\f100"}.jpui.icon.calendar:after{content:"\f109"}.jpui.icon.check:after{content:"\f11c"}.jpui.icon.checkmark:after{content:"\f11b"}.jpui.icon.contact:after{content:"\f11d"}.jpui.icon.contract:after{content:"\f103"}.jpui.icon.download:after{content:"\f113"}.jpui.icon.email:after{content:"\f11f"}.jpui.icon.exclamation:after{content:"\f104"}.jpui.icon.expanddown:after{content:"\f10e"}.jpui.icon.expandup:after{content:"\f119"}.jpui.icon.facebook:after{content:"\f112"}.jpui.icon.info-color:after{content:"\e62b"}.jpui.icon.linkedin:after{content:"\f102"}.jpui.icon.menulines:after{content:"\f105"}.jpui.icon.printer:after{content:"\f10f"}.jpui.icon.profile:after{content:"\f116"}.jpui.icon.progressleft:after{content:"\f118"}.jpui.icon.progressright:after{content:"\f108"}.jpui.icon.search:after{content:"\f10b"}.jpui.icon.secure:after{content:"\f107"}.jpui.icon.share:after{content:"\f11e"}.jpui.icon.twitter:after{content:"\f120"}.jpui.icon.youtube:after{content:"\f111"}.jpui.icon.close-small:after{content:"\e64f"}.jpui.icon.angledown:after{content:"\e62a"}.jpui.icon.angleleft:after{content:"\e635"}.jpui.icon.angleright:after{content:"\e646"}.jpui.icon.angleup:after{content:"\e64e"}.jpui.icon.info-i:after{content:"\e630"}.jpui.icon.downloadcheck:after{content:"\e602"}.jpui.icon.exclamationsoft:after{content:"\e600"}.jpui.icon.flag:after{content:"\e601"}.jpui.icon.gripper:after{content:"\e629"}.jpui.icon.more:after{content:"\e634"}.jpui.icon.play:after{content:"\e638"}.jpui.icon.speech:after{content:"\e64c"}.jpui.icon.searchx:after{content:"\e623"}.jpui.icon.feedback:after{content:"\e604"}.jpui.icon.auto-small:after{content:"\e133"}.jpui.icon.business-small:after{content:"\e166"}.jpui.icon.checking-small:after{content:"\e611"}.jpui.icon.commercial-small:after{content:"\e200"}.jpui.icon.confirmation:after{content:"\e616"}.jpui.icon.credit-small:after{content:"\e233"}.jpui.icon.gripperdown:after{content:"\e603"}.jpui.icon.gripperup:after{content:"\e24c"}.jpui.icon.grouped-arrow:after{content:"\e266"}.jpui.icon.home-small:after{content:"\e288"}.jpui.icon.instagram:after{content:"\e62d"}.jpui.icon.invest-small:after{content:"\e301"}.jpui.icon.mortgage-small:after{content:"\e305"}.jpui.icon.refresh:after{content:"\e63b"}.jpui.icon.reloadable-small:after{content:"\e308"}.jpui.icon.savings-small:after{content:"\e311"}.jpui.icon.exclamation-color:after{content:"\f115"}.jpui.icon.equal-housing-lender:after{content:"\e605"}.jpui.icon.expandfollow:after{content:"\f104"}.jpui.icon.grid:after{content:"\f10d"}.jpui.icon.list:after{content:"\f10c"}.jpui.icon.settings:after{content:"\f104"}.jpui.icon.sortarrow:after{content:"\f10a"}.jpui.icon.upload:after{content:"\f114"}.jpui.icon.close:after{content:"\e64f"}@media (min-width:992px){.jpui.tooltip .jpui.label{min-width:194px;max-width:388px}.jpui.icon.close:after{content:"\f11a"}}.jpui.icon.repeatpayment:after{content:"\e645"}@media (min-width:992px){.jpui.icon.repeatpayment:after{content:"\e644"}}.jpui.icon.pipe:after{content:"\007c"}.jpui.icon.plus:after{content:"\f103"}.jpui.icon.plus{-webkit-transform:rotate(45deg);-ms-transform:rotate(45deg);transform:rotate(45deg)}.jpui.icon.error{background-color:inherit!important;color:#bf2155!important}.jpui.icon.circle{text-align:center;border-radius:50%;width:1.5em;height:1.5em;line-height:1.5em}.jpui.icon.util.cursor:hover{cursor:pointer}@-moz-document url-prefix(){.jpui.select .wrap.right span{right:1px!important;background-color:#fff;height:38px}}.jpui.ad .nativetext .content .label,.jpui.ad .nativetext .title{font-size:.875rem;font-weight:600;color:#414042;letter-spacing:0;text-decoration:none}.jpui.ad .nativetext .content .body{font-size:.875rem;font-weight:400;color:#414042;letter-spacing:0;text-decoration:none}.jpui.ad .nativetext .content .body a,.jpui.ad .nativetext .content .body a:active,.jpui.ad .nativetext .content .body a:hover,.jpui.ad .nativetext .content .body a:visited{font-size:.875rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.ad .nativetext .content .link{font-size:.875rem;font-weight:600;letter-spacing:0;text-decoration:none;color:#2f738e}.jpui.ad .content .body,.jpui.ad .content .label,.jpui.ad .title{letter-spacing:0;text-decoration:none;font-size:.875rem;color:#414042}.jpui.ad .content .label,.jpui.ad .title{font-weight:600}.jpui.ad .content .body{font-weight:400}.jpui.ad .content .body a,.jpui.ad .content .body a:active,.jpui.ad .content .body a:hover,.jpui.ad .content .body a:visited{font-size:.875rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.ad .content .link{font-size:.875rem;font-weight:600;letter-spacing:0;text-decoration:none;color:#2f738e}.jpui.ad.explicit .content .body,.jpui.ad.explicit .content .label,.jpui.ad.explicit .content .link{color:#fff}.jpui.ad.explicit .content .label{font-size:1.5rem;font-weight:700;color:#fff;letter-spacing:0;text-decoration:none}@media screen and (min-width:768px) and (max-width:1199px){.jpui.ad.explicit{line-height:normal}.jpui.ad.explicit .content .label,.jpui.ad.explicit .title{font-size:.875rem;font-weight:600;color:#414042;letter-spacing:0;text-decoration:none}.jpui.ad.explicit .content .body{font-size:.875rem;font-weight:400;color:#414042;letter-spacing:0;text-decoration:none}.jpui.ad.explicit .content .body a,.jpui.ad.explicit .content .body a:active,.jpui.ad.explicit .content .body a:hover,.jpui.ad.explicit .content .body a:visited{font-size:.875rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.ad.explicit .content .link{font-size:.875rem;font-weight:600;letter-spacing:0;text-decoration:none;color:#2f738e}}.jpui.button .label{font-size:1rem;font-weight:400;color:#666;letter-spacing:0;text-decoration:none}.jpui.button.primary .label,.jpui.button:disabled .label{letter-spacing:0;text-decoration:none;font-size:1rem;font-weight:600}.jpui.button.primary .label{color:#fff}.jpui.button:disabled .label{color:#ccc}.jpui.checkbox .checkbox-label{font-size:1rem;font-weight:400;color:#414042;letter-spacing:0;text-decoration:none}.jpui.checkbox .checkbox-label a,.jpui.checkbox .checkbox-label a:active,.jpui.checkbox .checkbox-label a:hover,.jpui.checkbox .checkbox-label a:visited{font-size:1rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.description.list dt{font-size:.875rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}@media (min-width:768px){.jpui.description.list dt{font-size:1rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}}.jpui.description.list dd{font-size:1rem;font-weight:400;color:#414042;letter-spacing:0;text-decoration:none}.jpui.description.list dd a,.jpui.description.list dd a:active,.jpui.description.list dd a:hover,.jpui.description.list dd a:visited{font-size:1rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.draganddrop .text{font-size:1rem;font-weight:400;color:#414042;letter-spacing:0;text-decoration:none}.jpui.draganddrop .text a,.jpui.draganddrop .text a:active,.jpui.draganddrop .text a:hover,.jpui.draganddrop .text a:visited{font-size:1rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.dropdown .option a,.jpui.dropdown .option span{font-size:1rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}.jpui.fieldhelpertext{font-size:.75rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}.jpui.fieldhelpertext a,.jpui.fieldhelpertext a:active,.jpui.fieldhelpertext a:hover,.jpui.fieldhelpertext a:visited{font-size:.75rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.inlinemodalheader .title,.jpui.inlinemodalheader.blue .title,.jpui.inlinemodalheader.classic .title{font-weight:300;letter-spacing:0;text-decoration:none}.jpui.inlinemodalheader .title{font-size:1.5rem;color:#fff}@media screen and (min-width:768px){.jpui.inlinemodalheader .title{font-size:1.625rem}}.jpui.inlinemodalheader.classic .title{font-size:1.5rem;color:#666}@media screen and (min-width:768px){.jpui.inlinemodalheader.classic .title{font-size:1.625rem}}.jpui.inlinemodalheader.blue .title{font-size:1.5rem;color:#fff}@media screen and (min-width:768px){.jpui.inlinemodalheader.blue .title{font-size:1.625rem}}.jpui.input,.jpui.input:disabled{font-weight:400;letter-spacing:0;text-decoration:none;font-size:1rem}.jpui.input{color:#414042}.jpui.input:disabled{color:#bcbcbc}.jpui.fieldlabel.vertical,.jpui.inputlabel{font-size:.875rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}.jpui.fieldlabel.vertical.error{font-size:.875rem;font-weight:400;color:#bf2155;letter-spacing:0;text-decoration:none}.DATALABELH .jpui.fieldlabel.horizontal.error{font-size:1rem;font-weight:400;color:#bf2155;letter-spacing:0;text-decoration:none}.jpui.fieldlabel.error{color:#bf2155}.jpui.label.error.pointing,.jpui.label.info.pointing,.jpui.label.pointing,.jpui.label.success.pointing,.jpui.label.warning.pointing{font-size:.875rem;font-weight:400;letter-spacing:0;text-decoration:none;color:#fff}.jpui.label.pointing{color:rgba(0,0,0,.65)}.jpui.link{white-space:nowrap;font-size:.875rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.link.disabled{font-size:.875rem;font-weight:400;letter-spacing:0;text-decoration:none;color:#bcbcbc}.jpui.list .labelContainer,.jpui.list .listContainer{letter-spacing:0;text-decoration:none;font-weight:400;font-size:1rem}.jpui.list .labelContainer{color:#717171}.jpui.list .listContainer{color:#414042}.jpui.list .listContainer a,.jpui.list .listContainer a:active,.jpui.list .listContainer a:hover,.jpui.list .listContainer a:visited{font-size:1rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.modal .dialogTitle{font-size:1.125rem;font-weight:400;color:#414042;letter-spacing:0;text-decoration:none}@media screen and (min-width:768px){.jpui.modal .dialogTitle{font-size:1.25rem;font-weight:300}}.jpui.modal .additionalDialogContent,.jpui.modal .additionalDialogContent li,.jpui.modal .additionalDialogContent p,.jpui.modal .additionalDialogContent table,.jpui.modal .dialogMessage,.jpui.modal .dialogMessage li,.jpui.modal .dialogMessage p,.jpui.modal .dialogMessage table{font-size:1rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}.jpui.radiobutton .alternate,.jpui.select{font-size:1rem;font-weight:400;color:#414042;letter-spacing:0;text-decoration:none}.jpui.simple.table td,.jpui.simple.table th{letter-spacing:0;text-decoration:none;font-size:.875rem}.jpui.simple.table td{font-weight:400;color:#414042}.jpui.simple.table td a,.jpui.simple.table td a:active,.jpui.simple.table td a:hover,.jpui.simple.table td a:visited{font-size:.875rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.simple.table th{font-weight:600;color:#414042}.jpui.styledselect .js-input,.jpui.styledselect .option{font-size:1rem;font-weight:400;color:#414042;letter-spacing:0;text-decoration:none}.jpui.styledselect .option a,.jpui.styledselect .option a:active,.jpui.styledselect .option a:hover,.jpui.styledselect .option a:visited{font-size:1rem;font-weight:400;color:#126bc5;letter-spacing:0;text-decoration:none}.jpui.tabs a,.jpui.tabs a.active{font-size:.875rem;letter-spacing:0;text-decoration:none}.jpui.tabs a{font-weight:400;color:#717171}.jpui.tabs a.active{font-weight:600;color:#414042}.jpui.toggleswitch input[type=checkbox]+label div:before,.jpui.toggleswitch input[type=checkbox]:checked+label div:before{font-size:.875rem;font-weight:400;color:#717171;letter-spacing:0;text-decoration:none}
