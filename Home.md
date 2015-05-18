Welcome to the BREX-JavaClient documentation pages. For those who need a jump-start - see the unit-tests: 
---


import static org.junit.Assert.\*;  
import io.brex.RestAPI.Client.\*;  
import io.brex.RestAPI.Client.Model.\*;  
import io.brex.RestAPI.Client.Tools.\*;  

public class AllTests {

	protected static BrexConfig Config = new BrexConfig()
		.readKeyFrom( "user_key.txt" ); // use defaults aside from key
	
// <https://api.brex.io/docs/v1-company.json>  
	protected static ICompanyService cService = new CompanyService(Config);	
	
//  <https://api.brex.io/docs/v1-product.json>  
	protected static IProductService pService = new ProductService(Config);
	
	protected static String k360id = "77A5AD48BBB33E5E3A397FFC920C3885";
		
	@org.junit.Test
    public void CompanySearchByCountryAndRegistrationNumber()
    {
        Company[] companies = cService.companyRegnumSearch("AT", "375714x");
        assertTrue(companies[0].getName().startsWith("360kompany"));
    }

	@org.junit.Test
    public void CompanySearchByCountryAndName()
    {
		GeneralSearchQO gq = new GeneralSearchQO(); gq.Name = "360kompany";
        Company[] companies = cService.companyGeneralSearch("AT", gq) ;  
        assertTrue(companies[0].getRegistrationNumber().startsWith("375714x"));
    }
	
	@org.junit.Test
    public void CompanySearchByCountry_NameAndRegistrationNumber()
    {		
		GeneralSearchQO gq = new GeneralSearchQO(); gq.Number = "HRB42243 MÜNCHEN";
		Company[] companies = cService.companyGeneralSearch("DE", gq) ;  
		assertTrue(companies[0].getName().startsWith("Bayerische Motoren Werke Aktiengesellschaft"));
    }

	@org.junit.Test
    public void CompanyFullCompanyDetails()
    {
        Company found = cService.companyIdSearch(k360id, "full");
        assertTrue( found.getStatus().equals("LIVE") );
        assertTrue( found.getDateOfIncorporation().equals("2012-02-09") );
        assertTrue( found.getExtraData().get("email").startsWith("redcarpet@kompany.com") );
        assertTrue( found.getManagingDirectors().contains("Russell E. Perry") );
    }
	
	//	import javax.ws.rs.NotAllowedException
	@org.junit.Test( expected = Exception.class )
    public void CompanyAnnouncementsWithPublicSandboxKey()
    {
        Announcement[] found = cService.companyAnnouncementSearch(k360id);
    }
	
	// import javax.ws.rs.NotFoundException;
	@org.junit.Test( expected = Exception.class )
	public void accessNonAvailableItem() 
	{
		ProductDelivery pd = pService.orderRetrieve("02053334570FEF61A63C251E7EF2A82B___");
	}
	
	@org.junit.Test
    public void ProductsForSubjectSearch()
    {
        Product[] products = pService.productSearch(k360id);
        assertTrue(products.length >= 2);
    }
	
	@org.junit.Test
    public void ProductCheckAvailability()
    {
        Product available = pService.productAvailability("REPOFHFAT", k360id);
        assertTrue( available.getProvider() != null);
    }

	@org.junit.Test
    public void ProductOrderRetrieval()
    {
        ProductOrder order = pService.productBuyVanilla("REPOFHFAT", k360id);
        String orderId = null;
        assertTrue( (orderId = order.getIdentity()) != null);

        ProductDelivery retrieval = pService.orderRetrieve(orderId);
        assertEquals( "application/pdf", retrieval.getMimeType() );
    }

	@org.junit.Test
    public void placeOrderNotifier()
    {
        ProductOrder order = pService.productBuyVanilla("REPOFHFAT", k360id);
        String orderId = order.getIdentity();
        ProductOrderNotifier notifier = pService.createNotifier( orderId, "http://gms.at/RestCallback" );
        assertTrue( notifier.getNotifierType().toLowerCase().equals("get"));
    }
}