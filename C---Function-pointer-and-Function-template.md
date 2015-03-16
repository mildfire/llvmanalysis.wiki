C++ function pointer representation

//function declaration
bool action(std::string name);

typedef bool (*Action)(std::string);

std::vector<Action> actions;

actions.push_back(action);

std::map<std::string, Action> KeyActionMap;

keyActionMap.insert(std::pair<std::string, Action>("key1", action));

keyActionMap["key1"]("action one");

//I believe that function template is a better code style than function pointer.