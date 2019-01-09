IAP Promo 간단한 가이드 입니다.

**이 가이드는 UnityAds와 UnityIAP를 프로젝트에 이미 연동되어 있는 상태에서, 프로젝트에 IAPPromo를 어떻게 추가적으로 연동할 수 있는지를 설명합니다.**

# 1. IAP Promo 요구사항
Unity Service 의 Unity Analytics,Unity IAP(SDK 1.17이상),Unity Ads(SDK 2.2 이상)버전이 연동 되어 있어야 합니다.

# 2. IAP Promo Product Catalog 만들기
* 만약 Codeless IAP 방식으로 Unity IAP를 연동 하셨다면 이미 IAP Promo Product Catalog를 만드셨을 것 입니다.-->3번으로 가세요
* 만약 스크립트를 통해 Unity IAP를 연동하였다면 다음과 같은 스크립트를 사용하셨을 것입니다.
```
var builder = ConfigurationBuilder.Instance(StandardPurchasingModule.Instance());
builder.AddProduct(product_coins, ProductType.Consumable);
builder.AddProduct(product_hat, ProductType.NonConsumable);
builder.AddProduct(product_elite, ProductType.Subscription);
```
IAP Promo를 사용하기 위해서는 에디터에서 IAP Catalog를 JSON 형식으로 Export해야 해서 다음과 같이 코드를 수정해 주세요.
1. 유니티 에디터에서 Window > UnityIAP > IAP Catalog 를 선택 하여 IAP Catalog를 엽니다.
2. Products정보를 IAP Catalog에 복사 붙여 넣기 합니다.(Name,Product ID,Type,Price)
2. 기존에 구현한 Purchasing script에서 builder.AddProduct() 코드를 지우거나 주석 처리 합니다.
3. 하기 코드를 initializing IAP하기 전에 호출하여 Product list를 IAP Catalog에서 불러올수 있도록 합니다.
```
StandardPurchasingModule module     = StandardPurchasingModule.Instance();
ProductCatalog catalog = ProductCatalog.LoadDefaultCatalog();
ConfigurationBuilder builder = ConfigurationBuilder.Instance(module);
IAPConfigurationHelper.PopulateConfigurationBuilder(ref builder, catalog);

UnityPurchasing.Initialize(this, builder);
```
# 3. Product Catalog를 Export하기
IAP Catalog 윈도우 에서 App Store Export > Cloud JSON을 선택하여 Product Catalog를 Export 합니다.
(이 JSON 파일은 나중에 5번 대시보드 설정시 사용됩니다)

![](https://docs.unity3d.com/uploads/Main/ExportCatalogJSON.png)

# 4. IAPPromo를 보여주기 위해 코드 수정하기
1. 만약 UnityIAP Initialize하는 코드를 수동으로 호출 한다면(즉 CodelessIAP가 아닌 스크립트로 구현), UnityIAP Initialize가 UnityAds Initialize 하는 코드 보다 먼저 불려야 합니다.
자세한 설명은 [https://docs.unity3d.com/Manual/IAPPromoIntegration.html](https://docs.unity3d.com/Manual/IAPPromoIntegration.html) 링크 참고 부탁드립니다.

2. IAPPromo를 보여주는 코드는 유니티애즈에서 광고를 보여주는 코드와 동일한 형식으로 Advertisement.Show("yourIAPPromoPlacementId");
으로 호출 하면 됩니다.
```
public void ShowPromo()
{
    Advertisement.Show (placementID);
}
```
3. 만약 Personalized Placement(UnityAds와 IAPPromo를 동일한 PlacementID로 보여주는것)을 하시려면,
기존에 UnityAds Placement ID로 사용했던 Placement를 동일하게 사용 하면 됩니다.
즉 ```Advertisement.Show ("video");``` 와 같이 기존에 사용하던 placement id를 그대로 사용하면 됩니다.

**하지만 Personalized Placement를 하기위해서는 내부 시스템에 등록해야 하여, 반드시 유니티애즈 코리아(unityads.kr@unity3d.com)에 연락해주세요.**

# 5. 대시보드에서 IAPPromo 설정하기
하기 비디오 가이드를 참고해주세요.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=n3VdURNS2nk
" target="_blank"><img src="http://img.youtube.com/vi/n3VdURNS2nk/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

# 6. 참고 가이드
* 영문 가이드 : [https://docs.unity3d.com/Manual/IAPPromo.html](https://docs.unity3d.com/Manual/IAPPromo.html)
* 국문 가이드 : [https://docs.unity3d.com/kr/current/Manual/IAPPromo.html](https://docs.unity3d.com/kr/current/Manual/IAPPromo.html)


# 7. 기타 문의 사항
모두 한국어 문의 가능 합니다.
메일제목에 [IAPPromo]로 태그해주시면 감사하겠습니다.
* 유니티 공식 서포트 이메일 : support@unity3d.com
* 한국 유니티애즈 서포트 이메일 : unityads.kr@unity3d.com


