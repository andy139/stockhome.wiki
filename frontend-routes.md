# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar` (`Splash` don't have NavBar)
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/investment-property-marketplace`
  * `PropertyIndex`
  * `PropertyIndexItem`
* `/investment-property-details/:propertyId`
  * `PropertyShowComponent`
  * `PropertyMapComponent`
  * `FinancialsComponent`
  * `AnalysisComponent`
* `/equestrian`
  * `EquestrianIndex`
  * `EquestrianMapComponent`
  * `EquestrianIndexItem`
* `/equestrian/:equestrianId`
  * `EquestrianShowComponent`
  * `EquestrianMapComponent`
  * `FinancialsComponent`
  * `AnalysisComponent`
* `/seller-services`
  * `SellerShowComponent`
* `/seller-services/new`
  * `SellerFormComponent`
  * `SellerSearchComponent`
* `/seller-services/:propertyId/edit`
  * `SellerFormComponent`