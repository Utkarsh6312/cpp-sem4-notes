### 1st 
```cpp
#include <iostream>
#include <string>
#include <cmath>
#include <cstdlib>

// Preprocessor directives to set defaults if not provided during compilation
#ifndef MAX
#define MAX 12
#endif

#ifndef NDIG
#define NDIG 5
#endif

using namespace std;

// Helper function to check if a number is palindrome
bool isPalindrome(int num) {
    int original = num;
    int reversed = 0;
    
    while (num > 0) {
        int rem = num % 10;
        reversed = reversed * 10 + rem;
        num /= 10;
    }
    
    return original == reversed;
}

int main(int argc, char* argv[]) {
    // Check for exact number of arguments (1 for command + 2 arguments = 3)
    if (argc != 3) {
        cout << "Usage: " << argv[0] << " <N> <M>" << endl;
        return 1; // Terminate with error
    }

    // Convert string arguments to integers
    int N = stoi(argv[1]);
    int M = stoi(argv[2]);

    // Validate ranges
    if (N < 1 || N > MAX || M < 1 || M > NDIG) {
        cout << "Error: Supplied values are outside the valid ranges." << endl;
        return 1; // Terminate with error
    }

    int count = 0; // To keep track of how many palindromes we found
    
    // Calculate the starting number for an M-digit number (e.g., 100 for M=3)
    // pow() returns a double, so we cast it to int.
    int startNum = (M == 1) ? 1 : static_cast<int>(pow(10, M - 1));
    int endNum = static_cast<int>(pow(10, M)) - 1;

    // Find and print the first N palindromes
    for (int i = startNum; i <= endNum && count < N; ++i) {
        if (isPalindrome(i)) {
            cout << i << " ";
            count++;
        }
    }
    cout << endl;

    return 0; // Success
}
```

```cpp
// Yeh program M-digit numbers mein se pehle N palindromes dhundhta aur print karta hai.
// Agar compile karte waqt MAX aur NDIG ki values nahi di gayi, toh yeh default values
// use karega.

#include <iostream> // Input/Output operations ke liye, jaise cout (print karna) aur cin
                    // (input lena).
#include <string>   // String manipulation ke liye, jaise command line arguments ko
                    // handle karna.
#include <cmath>    // Mathematical functions ke liye, jaise pow() (power calculate
                    // karna).
#include <cstdlib>  // General utilities ke liye, jaise exit() ya atoi() (yahan direct
                    // use nahi, par good practice).

// Preprocessor directives to set defaults if not provided during compilation
// Agar compile karte waqt MAX define nahi kiya gaya hai, toh uski value 12 set kar do.
// Yeh ek tarah se default value hai.
#ifndef MAX
#define MAX 12 // Maximum allowed value for N (kitne palindromes dhundhne hain).
#endif

// Agar compile karte waqt NDIG define nahi kiya gaya hai, toh uski value 5 set kar do.
// Yeh bhi ek default value hai.
#ifndef NDIG
#define NDIG 5 // Maximum allowed value for M (kitne digits ka number hona chahiye).
#endif

using namespace std; // Standard namespace use kar rahe hain, taaki hum cout, endl,
                     // string jaise cheezein
                     // directly use kar sakein bina std:: lagaye.

// Helper function to check if a number is palindrome
// Yeh function check karta hai ki koi number palindrome hai ya nahi.
// Palindrome number woh hota hai jo aage se aur peeche se padhne par same ho (jaise
// 121, 343).
bool isPalindrome(int num) {
    int original = num; // Original number ko store kar lete hain, comparison ke liye.
    int reversed = 0;   // Reversed number ko store karne ke liye variable.

    // Jab tak number 0 se bada hai, tab tak loop chalao.
    while (num > 0) {
        int rem = num % 10; // Number ka last digit nikalte hain (remainder by 10).
                            // Jaise 121 % 10 = 1.
        reversed = reversed * 10 + rem; // Reversed number banate hain.
                                        // Pehle reversed ko 10 se multiply karte hain
                                        // (digits ko left shift karne ke liye),
                                        // phir current last digit add karte hain.
                                        // Example: reversed=0, rem=1 -> reversed=1
                                        // reversed=1, rem=2 -> reversed=12
                                        // reversed=12, rem=1 -> reversed=121
        num /= 10; // Number se last digit hata dete hain (integer division by 10).
                   // Jaise 121 / 10 = 12.
    }

    // Original number aur reversed number ko compare karte hain. Agar same hain toh
    // true, warna false.
    return original == reversed;
}

// Main function, program ka execution yahan se shuru hota hai.
// argc: Argument count (kitne arguments command line pe diye gaye).
// argv: Argument vector (arguments ki array, har argument ek string hota hai).
int main(int argc, char* argv[]) {
    // Check for exact number of arguments (1 for command + 2 arguments = 3)
    // Agar arguments ki sankhya 3 nahi hai (program ka naam + N + M), toh error message
    // dikhao.
    if (argc != 3) {
        // Usage message print karte hain, batate hain ki program ko kaise run karna
        // hai.
        // argv[0] program ka naam hota hai.
        cout << "Usage: " << argv[0] << " <N> <M>" << endl;
        return 1; // Error ke saath program ko terminate karte hain (non-zero return
                  // value).
    }

    // Convert string arguments to integers
    // Command line arguments strings hote hain, unhe integers mein convert karte hain.
    // stoi() function string to integer convert karta hai.
    int N = stoi(argv[1]); // Pehla argument N hai (kitne palindromes dhundhne hain).
    int M = stoi(argv[2]); // Dusra argument M hai (kitne digits ka number hona
                           // chahiye).

    // Validate ranges
    // Input values N aur M ko check karte hain ki woh valid range mein hain ya nahi.
    // N 1 se MAX (default 12) ke beech hona chahiye.
    // M 1 se NDIG (default 5) ke beech hona chahiye.
    if (N < 1 || N > MAX || M < 1 || M > NDIG) {
        cout << "Error: Supplied values are outside the valid ranges." << endl;
        return 1; // Error ke saath program ko terminate karte hain.
    }

    int count = 0; // Palindromes ki sankhya track karne ke liye variable.

    // Calculate the starting number for an M-digit number (e.g., 100 for M=3)
    // M-digit number kahan se shuru hota hai, woh calculate karte hain.
    // Agar M=1 hai, toh 1 se shuru hoga.
    // Agar M>1 hai, toh 10^(M-1) se shuru hoga (jaise M=3 ke liye 10^(3-1) = 10^2 =
    // 100).
    // pow() function double return karta hai, isliye use int mein convert (static_cast)
    // karna padta hai.
    int startNum = (M == 1) ? 1 : static_cast<int>(pow(10, M - 1));
    // M-digit number kahan par khatam hota hai, woh calculate karte hain.
    // Yeh 10^M - 1 hota hai (jaise M=3 ke liye 10^3 - 1 = 1000 - 1 = 999).
    int endNum = static_cast<int>(pow(10, M)) - 1;

    // Find and print the first N palindromes
    // startNum se endNum tak numbers ko iterate karte hain.
    // Loop tab tak chalega jab tak current number endNum se chhota ya barabar hai
    // AUR jab tak humne N palindromes nahi dhundh liye hain.
    for (int i = startNum; i <= endNum && count < N; ++i) {
        // Har number ko check karte hain ki woh palindrome hai ya nahi.
        if (isPalindrome(i)) {
            cout << i << " "; // Agar palindrome hai, toh use print karte hain.
            count++;          // Palindrome count ko badhate hain.
        }
    }
    cout << endl; // Saare palindromes print hone ke baad ek newline print karte hain.

    return 0; // Program successfully complete ho gaya (zero return value).
}
```
### 2nd
```cpp
#include <iostream>
using namespace std;

// Define the Queue structure
typedef struct {
    int front;
    int rear;
    int *data;
    int Qsize;
} Q;

// 1. Initialize the Q structure and dynamically allocate the array
int create(Q *pQ, int size) {
    if (pQ == nullptr) return 1;
    
    pQ->Qsize = size;
    pQ->front = -1; // -1 indicates empty
    pQ->rear = -1;  // -1 indicates empty
    pQ->data = new int[size];
    
    return 0; // Success
}

// 2. Deallocate the array and reset Q fields
int destroy(Q *pQ) {
    if (pQ == nullptr) return 1;
    
    delete[] pQ->data; // Free dynamically allocated memory
    pQ->data = nullptr;
    pQ->front = -1;
    pQ->rear = -1;
    pQ->Qsize = 0;
    
    return 0; // Success
}

// 3. Insert data at the rear of the Q
int enQ(Q *pQ, int data) {
    if (pQ == nullptr || pQ->data == nullptr) return 1;
    
    // Overflow condition: Formula used is rear == Qsize - 1
    if (pQ->rear == pQ->Qsize - 1) {
        return 1; // Failure
    }
    
    // If it's the very first element being inserted
    if (pQ->front == -1) {
        pQ->front = 0;
    }
    
    pQ->rear++; // Move rear pointer forward
    pQ->data[pQ->rear] = data; // Insert data
    
    return 0; // Success
}

// 4. Remove the front element and store it in *pData
int deQ(Q *pQ, int *pData) {
    if (pQ == nullptr || pQ->data == nullptr || pData == nullptr) return 1;
    
    // Underflow condition: Formula used is front == -1 or front > rear
    if (pQ->front == -1 || pQ->front > pQ->rear) {
        return 1; // Failure
    }
    
    *pData = pQ->data[pQ->front]; // Extract data
    pQ->front++; // Move front pointer forward
    
    return 0; // Success
}

// 5. Retrieve (without removing) the front element into *pData
int front(Q *pQ, int *pData) {
    if (pQ == nullptr || pQ->data == nullptr || pData == nullptr) return 1;
    
    // Underflow condition: Formula used is front == -1 or front > rear
    if (pQ->front == -1 || pQ->front > pQ->rear) {
        return 1; // Failure
    }
    
    *pData = pQ->data[pQ->front];
    
    return 0; // Success
}

// 6. Display Q elements from front to rear in FIFO order
int print(Q *pQ) {
    if (pQ == nullptr || pQ->data == nullptr) return 1;
    
    // Check if empty
    if (pQ->front == -1 || pQ->front > pQ->rear) {
        // According to the image, it doesn't specify an empty print format, 
        // but we can just return or print nothing.
        return 1;
    }
    
    // Loop from front to rear to maintain FIFO order display
    for (int i = pQ->front; i <= pQ->rear; ++i) {
        cout << pQ->data[i] << (i == pQ->rear ? "" : " ");
    }
    cout << endl;
    
    return 0; // Success
}

// Test Program (Exactly as provided in the problem statement)
int main() {
    Q q; int data;
    create(&q, 5);
    enQ(&q, 10); enQ(&q, 20); enQ(&q, 30);
    enQ(&q, 40); enQ(&q, 50);
    print(&q); // 10 20 30 40 50
    
    if (enQ(&q, 60) == 1)
        cout << "Q Overflow!" << endl;
        
    if (deQ(&q, &data) == 0)
        cout << "DeQd: " << data << endl;
        
    if (deQ(&q, &data) == 0)
        cout << "DeQd: " << data << endl;
        
    print(&q); // 30 40 50
    
    if (front(&q, &data) == 0)
        cout << "Front: " << data << endl;
        
    destroy(&q);
    return 0;
}
```
```cpp
// Yeh file ek simple Queue data structure ko implement karti hai,
// jismein hum elements ko 'first-in, first-out' (FIFO) order mein manage karte hain.
// Humne yahan ek array ka use karke Queue banaya hai.

#include <iostream> // Input/Output operations ke liye yeh header file include karte
                    // hain
using namespace std; // Standard namespace use kar rahe hain taaki 'cout', 'endl' jaise
                     // cheezein direct use kar sakein

// Define the Queue structure
// Yeh hamari Queue ka blueprint hai. Ismein Queue se related saari information store
// hogi.
typedef struct {
    int front; // 'front' pointer batata hai ki Queue mein pehla element kahan hai.
               // Jab Queue empty hoti hai, toh iski value -1 hoti hai.
    int rear;  // 'rear' pointer batata hai ki Queue mein last element kahan hai.
               // Naye elements yahi se add hote hain. Jab Queue empty hoti hai, toh
               // iski value -1 hoti hai.
    int *data; // 'data' ek integer array ka pointer hai, jahan hum Queue ke actual
               // elements store karenge.
               // Yeh dynamically allocate hoga.
    int Qsize; // 'Qsize' batata hai ki hamari Queue ki maximum capacity kitni hai,
               // yaani kitne elements store ho sakte hain.
} Q; // 'Q' is structure ka naya naam hai, ab hum 'struct Q' ki jagah sirf 'Q' likh
     // sakte hain.

// 1. Initialize the Q structure and dynamically allocate the array
// Yeh function ek nayi Queue banata hai aur usko initialize karta hai.
int create(Q *pQ, int size) {
    // Pehle check karte hain ki 'pQ' pointer valid hai ya nahi. Agar 'nullptr' hai, toh
    // error hai.
    if (pQ == nullptr) return 1; // 1 return karna matlab operation fail ho gaya.
    
    pQ->Qsize = size; // Queue ki maximum size set karte hain jo user ne provide ki hai.
    pQ->front = -1;   // Shuru mein Queue empty hoti hai, isliye 'front' ko -1 set karte
                      // hain.
    pQ->rear = -1;    // 'rear' ko bhi -1 set karte hain, jo empty Queue ko indicate
                      // karta hai.
    pQ->data = new int[size]; // 'new' operator se 'size' jitne integers ke liye memory
                              // allocate karte hain
                              // aur uska address 'pQ->data' mein store karte hain.
    
    return 0; // 0 return karna matlab operation successfully complete ho gaya.
}

// 2. Deallocate the array and reset Q fields
// Yeh function Queue dwara use ki gayi memory ko free karta hai aur Queue ko reset
// karta hai.
int destroy(Q *pQ) {
    // Pehle check karte hain ki 'pQ' pointer valid hai ya nahi.
    if (pQ == nullptr) return 1; // Invalid pointer, operation fail.
    
    delete[] pQ->data; // 'delete[]' operator se woh memory free karte hain jo 'new
                       // int[size]' se allocate ki thi.
                       // '[]' lagana zaroori hai kyunki humne ek array allocate kiya
                       // tha.
    pQ->data = nullptr; // Memory free karne ke baad, pointer ko 'nullptr' set kar dete
                        // hain
                        // taaki woh kisi invalid memory location ko point na kare.
    pQ->front = -1;     // Queue ko empty state mein reset karte hain.
    pQ->rear = -1;      // Queue ko empty state mein reset karte hain.
    pQ->Qsize = 0;      // Queue ki size ko bhi 0 kar dete hain.
    
    return 0; // Success.
}

// 3. Insert data at the rear of the Q (Enqueue operation)
// Yeh function Queue mein ek naya element add karta hai. Elements hamesha 'rear' se add
// hote hain.
int enQ(Q *pQ, int data) {
    // Pehle check karte hain ki Queue structure aur uska data array valid hain ya nahi.
    if (pQ == nullptr || pQ->data == nullptr) return 1; // Invalid Queue, operation
                                                        // fail.
    
    // Overflow condition: Check karte hain ki Queue full toh nahi hai.
    // Agar 'rear' pointer Queue ki maximum size ke last index par hai, toh Queue full
    // hai.
    if (pQ->rear == pQ->Qsize - 1) {
        return 1; // Failure, Queue full hai (Overflow).
    }
    
    // Agar yeh Queue mein pehla element add ho raha hai (yaani Queue abhi tak empty
    // thi),
    // toh 'front' pointer ko 0 par set karte hain.
    if (pQ->front == -1) {
        pQ->front = 0;
    }
    
    pQ->rear++; // 'rear' pointer ko ek position aage badhate hain.
    pQ->data[pQ->rear] = data; // Naye element ko 'rear' position par insert karte hain.
    
    return 0; // Success.
}

// 4. Remove the front element and store it in *pData (Dequeue operation)
// Yeh function Queue se sabse pehle aaye hue element ko remove karta hai. Elements
// hamesha 'front' se remove hote hain.
int deQ(Q *pQ, int *pData) {
    // Pehle check karte hain ki Queue structure, uska data array, aur 'pData' pointer
    // valid hain ya nahi.
    if (pQ == nullptr || pQ->data == nullptr || pData == nullptr) return 1; // Invalid input,
                                                                            // operation fail.
    
    // Underflow condition: Check karte hain ki Queue empty toh nahi hai.
    // Agar 'front' -1 hai (Queue kabhi use hi nahi hui ya destroy ho gayi)
    // ya 'front' 'rear' se aage nikal gaya hai (saare elements remove ho chuke hain),
    // toh Queue empty hai.
    if (pQ->front == -1 || pQ->front > pQ->rear) {
        return 1; // Failure, Queue empty hai (Underflow).
    }
    
    *pData = pQ->data[pQ->front]; // 'front' par jo element hai, usko 'pData' mein copy
                                  // karte hain.
                                  // Yeh element ab Queue se "remove" ho gaya hai
                                  // (conceptually).
    pQ->front++; // 'front' pointer ko ek position aage badhate hain.
                 // Ab naya 'front' element agla element hoga.
    
    return 0; // Success.
}

// 5. Retrieve (without removing) the front element into *pData
// Yeh function Queue ke sabse pehle element ko dekhta hai, lekin usko remove nahi
// karta.
int front(Q *pQ, int *pData) {
    // Pehle check karte hain ki Queue structure, uska data array, aur 'pData' pointer
    // valid hain ya nahi.
    if (pQ == nullptr || pQ->data == nullptr || pData == nullptr) return 1; // Invalid input,
                                                                            // operation fail.
    
    // Underflow condition: Check karte hain ki Queue empty toh nahi hai.
    // Same logic as deQ for checking empty queue.
    if (pQ->front == -1 || pQ->front > pQ->rear) {
        return 1; // Failure, Queue empty hai (Underflow).
    }
    
    *pData = pQ->data[pQ->front]; // 'front' par jo element hai, usko 'pData' mein copy
                                  // karte hain.
                                  // Yahan 'front' pointer ko aage nahi badhate kyunki
                                  // hum element ko remove nahi kar rahe.
    
    return 0; // Success.
}

// 6. Display Q elements from front to rear in FIFO order
// Yeh function Queue ke saare elements ko 'front' se 'rear' tak print karta hai.
int print(Q *pQ) {
    // Pehle check karte hain ki Queue structure aur uska data array valid hain ya nahi.
    if (pQ == nullptr || pQ->data == nullptr) return 1; // Invalid Queue, operation
                                                        // fail.
    
    // Check karte hain ki Queue empty toh nahi hai.
    // Agar empty hai, toh kuch print karne ki zaroorat nahi.
    if (pQ->front == -1 || pQ->front > pQ->rear) {
        // Empty Queue ke liye hum yahan kuch print nahi kar rahe, bas return kar rahe
        // hain.
        // Agar chahein toh "Queue is empty" jaisa message print kar sakte hain.
        return 1; // Failure (yaani Queue empty thi, kuch print nahi hua).
    }
    
    // Loop 'front' se shuru hokar 'rear' tak chalta hai.
    // Isse elements FIFO (First-In, First-Out) order mein print hote hain.
    for (int i = pQ->front; i <= pQ->rear; ++i) {
        cout << pQ->data[i] << (i == pQ->rear ? "" : " "); // Element print karte hain.
                                                            // Last element ke baad
                                                            // space nahi aayega.
    }
    cout << endl; // Saare elements print hone ke baad ek newline character print karte
                  // hain.
    
    return 0; // Success.
}

// Test Program (Exactly as provided in the problem statement)
// Yeh 'main' function hamari Queue implementation ko test karta hai.
int main() {
    Q q; // 'q' naam ka ek Queue object banate hain.
    int data; // Ek integer variable 'data' banate hain jismein hum dequeued ya front
              // element store karenge.

    create(&q, 5); // 5 size ki ek Queue 'q' banate hain.
    
    // Queue mein elements add karte hain (Enqueue operations).
    enQ(&q, 10); 
    enQ(&q, 20); 
    enQ(&q, 30);
    enQ(&q, 40); 
    enQ(&q, 50);
    
    print(&q); // Queue ke current elements print karte hain. Output: 10 20 30 40 50
    
    // Ek aur element add karne ki koshish karte hain. Kyunki Queue ki size 5 hai aur 5
    // elements already hain,
    // yeh operation fail hona chahiye (Overflow).
    if (enQ(&q, 60) == 1) // Agar enQ function 1 return karta hai (failure), toh...
        cout << "Q Overflow!" << endl; // ... "Q Overflow!" print karte hain.
        
    // Queue se elements remove karte hain (Dequeue operations).
    if (deQ(&q, &data) == 0) // Agar deQ function 0 return karta hai (success), toh...
        cout << "DeQd: " << data << endl; // ... remove kiya gaya element print karte
                                          // hain. Output: DeQd: 10
        
    if (deQ(&q, &data) == 0) // Ek aur element remove karte hain.
        cout << "DeQd: " << data << endl; // Output: DeQd: 20
        
    print(&q); // Ab Queue ke remaining elements print karte hain. Output: 30 40 50
    
    // Queue ke front element ko dekhte hain, bina remove kiye.
    if (front(&q, &data) == 0) // Agar front function 0 return karta hai (success),
                               // toh...
        cout << "Front: " << data << endl; // ... front element print karte hain.
                                           // Output: Front: 30
        
    destroy(&q); // Jab Queue ka kaam khatam ho jaye, toh uski memory ko free kar dete
                 // hain.
    return 0; // Program successfully complete ho gaya.
}
```