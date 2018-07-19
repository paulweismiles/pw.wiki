
# Decedent hover over CSS

## Prob: unable to find specific css for the "hover three dots" 

``

Html Element looks like this

`<button class="zero-margin flex-button align-self-stretch md-button md-primoExplore-theme md-ink-ripple layout-align-center-center layout-column" type="button" ng-transclude="" tabindex="0" role="listitem" layout="column" layout-align="center center" ng-if="$ctrl.showMoreOptionsButton()" (click)="$ctrl.disableMobileMenu()" id="more-links-button" translate-attr-title="mainmenu.label.moreoptions" aria-label=""><span class="item-content" aria-label="More Options" translate-attr-title="mainmenu.label.moreoptions"><prm-icon icon-type="svg" svg-icon-set="primo-ui" icon-definition="dots-horizontal"><md-icon md-svg-icon="primo-ui:dots-horizontal" alt="" class="md-primoExplore-theme" aria-hidden="true"><svg id="dots-horizontal" width="100%" height="100%" viewBox="0 0 24 24" y="120" xmlns="http://www.w3.org/2000/svg" fit="" preserveAspectRatio="xMidYMid meet" focusable="false">
        <path d="M16,12A2,2 0 0,1 18,10A2,2 0 0,1 20,12A2,2 0 0,1 18,14A2,2 0 0,1 16,12M10,12A2,2 0 0,1 12,10A2,2 0 0,1 14,12A2,2 0 0,1 12,14A2,2 0 0,1 10,12M4,12A2,2 0 0,1 6,10A2,2 0 0,1 8,12A2,2 0 0,1 6,14A2,2 0 0,1 4,12Z"></path>
    </svg></md-icon><prm-icon-after parent-ctrl="$ctrl"></prm-icon-after></prm-icon></span><div class="md-ripple-container" style=""></div></button>`


// the css taget is this
+#more-links-button:hover span prm-icon md-icon svg[id^='dots-horizontal'] {
+    color: white;
+}

