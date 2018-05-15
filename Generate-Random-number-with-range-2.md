  @objc func firtBtnClick(){
        
      //  let myRandom = arc4random_uniform(6) // it carry value from 0 to 5
      // firstLabel.text = "\(myRandom)"
        
//        let myRandom2 = arc4random_uniform(10) + 10
//          firstLabel.text = "\(myRandom2)"
//


        firstLabel.text = "\(generateRandomNumber(10, 20, 4))"

        
    }
    
    func generateRandomNumber(_ from:Int, _ to:Int, _ qut:Int?) -> [Int]
    {
        var myRandomNumbers = [Int]() //All our generated numbers
        var numberOfNumbers = qut //How many numbers to generate
        
        let lower = UInt32(from) //Generate from this number..
        let higher = UInt32(to+1) //To this one
        
        if numberOfNumbers == nil || numberOfNumbers! > (to-from) + 1
        {
            numberOfNumbers = (to-from) + 1
        }
        
        while myRandomNumbers.count != numberOfNumbers
        {
            let myNumber = arc4random_uniform(higher - lower) + lower
            
            if !myRandomNumbers.contains(Int(myNumber))
            {
                myRandomNumbers.append(Int(myNumber))
            }
        }
        
        return myRandomNumbers
    }