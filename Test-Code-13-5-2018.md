

import Foundation
import UIKit






import Foundation
import UIKit



class RegistrationViewController: UIViewController, UIWebViewDelegate {
    
    override func viewDidLoad() {
        super.viewDidLoad()
       
      //  let rightBarBtn = UIBarButtonItem(title: "Refresh", style: .plain, target: self, action: #selector(refreshBarBtnClick))
        let rightBarBtn = UIBarButtonItem(barButtonSystemItem: .refresh, target: self, action: #selector(refreshBarBtnClick))
        navigationItem.rightBarButtonItem = rightBarBtn
        
        // https://ibanking.mblbd.com/
        
        setupWebView()
    }
    
    @objc func refreshBarBtnClick(){
        
        print("refresh btn click")
       // webView.reload()
        
        request()
    }
    
    let webView: UIWebView = {
        
        let webView = UIWebView()
        
        return webView
    }()
    
    
    fileprivate func request() {
        if let url = URL(string: "https://ibanking.mblbd.com/") {
            let request = URLRequest(url: url)
            webView.loadRequest(request)
        }
    }
    
    func setupWebView(){
        
        webView.frame = CGRect(x: 0, y: 0, width: self.view.frame.width, height: self.view.frame.height)
        
        webView.delegate = self
        
        request()
        
        self.view.addSubview(webView)
    }
    
    
    func webView(_ webView: UIWebView, didFailLoadWithError error: Error) {
        print("webview did fail load with error: \(error)")
        
        let message: String = error.localizedDescription
        
        let alert = UIAlertController(title: "something", message: message, preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "Ok", style: .default) { action in
            // use action here
        })
        self.present(alert, animated: true)
    }
    
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }
    
    
}



class CustomTabBarController: UITabBarController{
    override func viewDidLoad() {
        super.viewDidLoad()
    
    let controller = RegistrationViewController()
    controller.navigationItem.title = "Registration"
    let navigationController = UINavigationController(rootViewController: controller)
    
    navigationController.title = "Web"
    navigationController.tabBarItem.image = UIImage(named: "letter")?.withRenderingMode(.alwaysOriginal)
    
    
    
    let greenController = GreenViewController()
    greenController.navigationItem.title = "Green"
    let greenNavigationController = UINavigationController(rootViewController: greenController)
    
    greenNavigationController.tabBarItem.title = "Green"
    greenNavigationController.tabBarItem.image = UIImage(named: "letter")?.withRenderingMode(.alwaysOriginal)
    
    
    let darkgrayController = DarkGrayViewController()
    darkgrayController.navigationItem.title = "DarkGray"
    let darkgrayNavigationController = UINavigationController(rootViewController: darkgrayController)
    darkgrayNavigationController.tabBarItem.title = "DarkGray"
    darkgrayNavigationController.tabBarItem.image = UIImage(named: "letter")?.withRenderingMode(.alwaysOriginal)
    
    
    viewControllers = [navigationController,greenNavigationController,darkgrayNavigationController]
    
    tabBar.isTranslucent = false
    
    let topBorder = CALayer()
    topBorder.frame = CGRect(x: 0,y: 0, width: 1000, height: 0.5)
    topBorder.backgroundColor = UIColor.gray.cgColor
    
    tabBar.layer.addSublayer(topBorder)
    tabBar.clipsToBounds = true
//tabBar.barTintColor = .white
    }
    
}



class GreenViewController : UIViewController{
    
    override func viewDidLoad() {
        super.viewDidLoad()
        self.view.backgroundColor = UIColor.green
        
    }
    
}



class DarkGrayViewController: UIViewController{
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        self.view.backgroundColor = UIColor.darkGray
    } }


