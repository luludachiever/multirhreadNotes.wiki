if we use mutext lock, then we have to unlock,
class A {    
bool function() {
  m.lock();    
  if () {    
     m.unlock();    
     return true;    
  }    
  m.unlock();    
  return false;    
}    
mutex m;

}