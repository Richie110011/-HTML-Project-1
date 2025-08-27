export default function Navbar() {
  return (
    <nav className="w-full bg-white shadow-md fixed top-0 left-0 z-50">
      <div className="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
        {/* Logo / Brand */}
        <h1 className="text-2xl font-bold text-gray-900">MyPortfolio</h1>

        {/* Navigation Links */}
        <ul className="hidden md:flex space-x-8 text-gray-700 font-medium">
          <li><a href="#home" className="hover:text-gray-900">Home</a></li>
          <li><a href="#about" className="hover:text-gray-900">About</a></li>
          <li><a href="#work" className="hover:text-gray-900">Work</a></li>
          <li><a href="#resume" className="hover:text-gray-900">Resume</a></li>
          <li><a href="#contact" className="hover:text-gray-900">Contact</a></li>
        </ul>

        {/* Mobile Menu Button */}
        <button className="md:hidden flex flex-col space-y-1">
          <span className="w-6 h-0.5 bg-gray-800"></span>
          <span className="w-6 h-0.5 bg-gray-800"></span>
          <span className="w-6 h-0.5 bg-gray-800"></span>
        </button>
      </div>
    </nav>
  );
}
# -HTML-Project-1
