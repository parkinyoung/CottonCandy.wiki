	@Test
	public void childParentTest() {
		ClassPathResource resource = new ClassPathResource("static/data.csv");
		try {
			Path path = Paths.get(resource.getURI());
			Files.lines(path)
				.map(r -> r.split(","))
				.forEach(l -> {
					String name = l[0];
					String age = l[1];
					String sex = l[2];

					System.out.println("name : " + name + " age : " + age + " sex : " + sex);
				});
		} catch (IOException e) {
			log.error("{}", e.getMessage(), e);
		}
	}